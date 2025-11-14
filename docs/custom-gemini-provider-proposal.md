# Custom Gemini Provider Implementation Proposal

**Document version:** 0.1  
**Date:** 2024-11-14  
**Audience:** Dayflow AI Platform (Product, macOS, Backend, QA, Security)  
**Branch:** `plan-custom-gemini-provider-proposal`

---

## 1. Background & Goals

Dayflow currently ships a Google-hosted Gemini integration that follows the architecture documented in `CodeMaps.md` (§Architecture Overview → AI Processing Pipeline). The next iteration needs to unlock third-party Gemini-compatible deployments while preserving the reliability, prompts, retry logic, and telemetry we rely on today.

**Goal:** design a base-URL-enabled Gemini provider that matches feature parity with `GeminiDirectProvider`, allows end users to point Dayflow at compatible proxies/self-hosted endpoints, and adds the guardrails required for safe configuration, storage, and analytics.

**Non-goals:** building the third-party service itself, changing the local Ollama flow, or modifying CI/CD workflows.

---

## 2. Desired Provider Experience

1. Settings → Providers gains a "Gemini (Custom Base URL)" option next to the existing Google-hosted Gemini choice.
2. Selecting the custom option launches the familiar Gemini setup modal (as in `LLMProviderSetupView`), but with additional fields for:
   - Custom base URL (validated HTTPS origin)  
   - Optional display label  
   - API key (stored in Keychain, same detail level as the Google flow)
3. Dayflow reuses the upload → `generateContent` flow, prompts, retry logic, logging, analytics, and timeline generation exactly as today; the only change is the target host.
4. Diagnostics ("Test connection") runs end-to-end checks against the configured host and surfaces actionable, redacted error messages.
5. Settings and onboarding clearly distinguish "Gemini (Google-hosted)" vs. "Gemini (Custom)" and allow users to flip between them without losing stored credentials.
6. Analytics captures adoption metrics (opt-in counts, validation success/failure) without leaking user-specified URLs or API secrets.

---

## 3. Current Architecture Summary (see `CodeMaps.md` §§4–7)

- **Provider abstraction:** `LLMProvider` protocol implemented by `GeminiDirectProvider`, `OllamaProvider`, and `DayflowBackendProvider` (`Core/AI`).
- **Factory & orchestration:** `LLMService` reads `LLMProviderType` from `UserDefaults` (`llmProviderType` key) and instantiates a concrete provider; batch processing persists analytics and cards (`Core/AI/LLMService.swift`).
- **Gemini direct flow:** `GeminiDirectProvider` handles resumable upload, `generateContent`, prompt building, retries, and error logging (`Core/AI/GeminiDirectProvider.swift`). Endpoints are hard-coded to `https://generativelanguage.googleapis.com/...`.
- **Configuration storage:** API keys live in Keychain (`KeychainManager`); model preference and prompts live in `UserDefaults`.
- **Telemetry:** `LLMLogger` + `StorageManager.llm_calls` trace provider/model/latency; PostHog events (see `AnalyticsEventDictionary.md`) include `llm_provider_selected`, `analysis_batch_started/completed/failed`.

The proposal extends these components without breaking existing Google-hosted behavior.

---

## 4. Proposed Technical Design

### 4.1 Update `LLMProviderType`, factories, and analytics plumbing

1. **Extend the enum:**
   ```swift
   enum LLMProviderType: Codable {
       case geminiDirect                          // existing Google-hosted flow
       case geminiCustom(config: GeminiCustomConfiguration)
       case dayflowBackend(endpoint: String = "https://api.dayflow.app")
       case ollamaLocal(endpoint: String = "http://localhost:11434")
   }

   struct GeminiCustomConfiguration: Codable, Equatable {
       let baseURL: URL            // normalized, HTTPS, no trailing slash
       let label: String?          // optional friendly name for UI
       let lastValidatedAt: Date?  // stored for telemetry / UX
   }
   ```
2. **Storage:** keep using `UserDefaults.standard.data(forKey: "llmProviderType")`. Add a migration guard in `LLMService.providerType` so existing `geminiDirect` payloads continue decoding.
3. **Provider factory (`LLMService`):**
   - `case .geminiDirect` → instantiate with `GeminiEndpoints.googleHosted` (see §4.2).  
   - `case .geminiCustom(let config)` → instantiate with `GeminiEndpoints.custom(baseURL: config.baseURL)`.
   - Update `providerName()` to return `"gemini"` for direct and `"gemini-custom"` for custom; funnel this through the analytics payloads (`analysis_batch_*`, `LLMLogger`).
4. **Keychain separation:** store custom-provider API keys under a distinct service name (e.g., `gemini-custom`) to avoid unintentional cross-use.
5. **Analytics:** extend person property `current_llm_provider` and event payloads to use `gemini_custom` vs. `gemini`. Mask hostname in telemetry (e.g., hash or redact to top-level domain) before sending.

### 4.2 Refactor Gemini provider abstraction

To avoid duplicating the 2,000+ lines of `GeminiDirectProvider`, parameterize it with endpoint metadata instead of branching logic.

1. Introduce a lightweight descriptor:
   ```swift
   struct GeminiEndpoints: Codable, Equatable {
       let upload: URL              // e.g., https://host/upload/v1beta/files
       let generateContentBase: URL // e.g., https://host/v1beta/models

       static let googleHosted = GeminiEndpoints(
           upload: URL(string: "https://generativelanguage.googleapis.com/upload/v1beta/files")!,
           generateContentBase: URL(string: "https://generativelanguage.googleapis.com/v1beta/models")!
       )

       static func custom(baseURL: URL) -> GeminiEndpoints {
           let sanitized = baseURL.sanitizingTrailingSlash()
           return GeminiEndpoints(
               upload: sanitized.appendingPathComponent("upload/v1beta/files"),
               generateContentBase: sanitized.appendingPathComponent("v1beta/models")
           )
       }
   }
   ```
   - `GeminiCustomConfiguration.baseURL` stores the origin; endpoints derive relative paths, assuming third parties mirror Google’s REST surface. Future iterations can expose advanced path overrides if needed.
2. Update `GeminiDirectProvider` constructor:
   ```swift
   final class GeminiProvider: LLMProvider {
       init(apiKey: String,
            preference: GeminiModelPreference,
            endpoints: GeminiEndpoints = .googleHosted,
            label: String? = nil) { ... }
   }
   ```
   - Optionally keep the filename (`GeminiDirectProvider`) but rename internally; direct users pass `.googleHosted`, custom users pass `.custom(baseURL:)`.
3. Replace hard-coded `fileEndpoint` and `endpointForModel` with values computed from `GeminiEndpoints`. The rest of the upload/retry/prompt code remains untouched, guaranteeing feature parity.
4. Where we log endpoints (e.g., curl command generation), redact hostnames for custom providers (e.g., show `https://***redacted***` or only host + `…`).

### 4.3 Configuration storage & feature gating

| Configuration | Storage | Key / Service | Notes |
|---------------|---------|---------------|-------|
| Custom base URL & label | `UserDefaults` | `geminiCustomConfiguration` (JSON) | Encodes `GeminiCustomConfiguration`; validation occurs on write. |
| Custom API key | Keychain | `com.teleportlabs.dayflow.apikeys.gemini-custom` | Use existing `KeychainManager`; share UI affordances with direct Gemini. |
| Feature toggle | `UserDefaults` or remote config | `enableGeminiCustomProvider` | Default `false`; toggled via hidden developer setting or remote rollout. |
| Last successful validation | `UserDefaults` (`GeminiCustomConfiguration.lastValidatedAt`) | Updated on Test Connection success. |

Migration helper: when a user switches from direct → custom, offer to copy the existing Keychain entry (with user confirmation); retain direct key for quick rollback.

### 4.4 Base URL validation, security, and failure messaging

**Validation rules (enforced client-side and before persistence):**
- Must parse as `URLComponents` with scheme `https`.  
  - Allow `http://localhost` and `http://127.0.0.1` for development behind a hidden "Allow insecure local endpoints" toggle.  
- Require host + optional port. Disallow userinfo (`user:pass@`), query, or fragment components.  
- Strip trailing slashes; store canonicalized origin.  
- Reject private link-local ranges unless explicitly opted-in via developer toggle (prevents SSRF).

**Validation helper (pseudocode):**
```swift
func validateGeminiBaseURL(_ raw: String, allowInsecureLocal: Bool) throws -> URL {
    guard let components = URLComponents(string: raw.trimmingCharacters(in: .whitespacesAndNewlines)) else {
        throw ValidationError.invalidFormat
    }
    guard let scheme = components.scheme?.lowercased(), scheme == "https" || (allowInsecureLocal && components.host?.isLocalhost == true) else {
        throw ValidationError.insecureScheme
    }
    guard let host = components.host, !host.isEmpty else {
        throw ValidationError.missingHost
    }
    guard components.user == nil && components.password == nil && components.query == nil && components.fragment == nil else {
        throw ValidationError.containsDisallowedComponents
    }
    return components.makeURLWithoutTrailingSlash()
}
```

**Security considerations:**
- Redact base URL and API key from analytics/logging (`LLMLogger`, `GeminiProvider.logCurlCommand`). For custom providers, show only the scheme + host hashed (e.g., `hash(hostname)`).
- Ensure resumable upload temporary files continue to be deleted (`GeminiDirectProvider` already `defer` removes them).
- Rate limiting/backoff logic remains unchanged; 503 recovery still applies.
- Update `AnalyticsService` and `Sentry` breadcrumbs to avoid leaking raw endpoint strings.

**Failure messaging (Settings/Test Connection & batch processing):**
- Invalid base URL: "Base URL must start with https:// and point to a Gemini-compatible host (example: https://gemini-proxy.example.com)."
- TLS error / certificate mismatch: "Secure connection to {host} failed. Check the certificate or switch back to Google-hosted Gemini."
- 401/403: reuse current unauthorized messaging but mention custom host.
- Timeout: "{host} did not respond. Verify the service is reachable from this Mac."

### 4.5 Persistence & analytics updates

1. **`llm_calls` table:** no schema change; ensure `provider` column writes `"gemini"` or `"gemini-custom"`. Consider capturing `endpoint_host_hash` in `metadata` JSON if we need host-level analytics without PII.
2. **`AnalysisService` events:** add optional property `custom_provider: bool`, plus `endpoint_host_hash` (SHA256) when custom is used.
3. **New PostHog events (documented in `AnalyticsEventDictionary.md`):**
   - `custom_gemini_provider_enabled` (props: `host_hash`, `copied_api_key: bool`).
   - `custom_gemini_test_succeeded` / `custom_gemini_test_failed` (props: `error_category`).
   - Update existing `provider_setup_completed` to include `gemini_custom` value.
4. **Logging hygiene:** extend `LLMLogger` redaction list to replace full URLs in request/response bodies with `[custom-gemini-url]` tokens.

### 4.6 UI / UX changes

#### 4.6.1 Settings → Providers (`SettingsView`)
- Add a new provider card next to Gemini/Ollama/Dayflow with copy: "Gemini (Custom Base URL) – Bring your own Gemini-compatible endpoint."
- If feature flag disabled, hide card completely.
- Selecting the card opens `LLMProviderSetupView` in "gemini_custom" mode.
- Show read-only summary once configured: label or hostname, last validation timestamp, "Change" button.
- Provide inline editing for base URL with validation feedback (color-coded pill + message below field).

#### 4.6.2 Onboarding flow (`OnboardingLLMSelectionView`, `LLMProviderSetupView`)
- Include "Gemini (Custom)" tile in selection grid; show tooltip explaining requirements (Gemini-compatible API, API key, HTTPS).
- Reuse existing stepper (API key entry, connection test) with new base URL step inserted before key entry.
- Provide documentation link (opens `docs/custom-gemini-provider-guide` in-app, to be created in future iteration).
- When onboarding completes with custom provider, mark analytics `llm_provider_selected` with `gemini_custom`.

#### 4.6.3 Diagnostics / Test Connection (`TestConnectionView`)
- Accept endpoints from `GeminiCustomConfiguration` and attempt:  
  1. HEAD/GET `upload` endpoint (expect 401/403/200).  
  2. POST minimal `generateContent` with `modelPreference.primary`.  
- Show progress UI ("Validating base URL", "Testing authentication") and redact host in logs shown to user (display host, not full path).
- Persist `lastValidatedAt` on success; set `geminiCustomValidationStatus` for UI badges.

### 4.7 Migration & backwards compatibility

- Existing users remain on `.geminiDirect`; no automatic migration.
- If a user previously selected `geminiDirect` and stored an API key, offer a one-click "Copy Google Gemini API key to custom provider" (leaves original untouched).
- `UserDefaultsMigrator` update: ensure stale `chatGPTClaude` selection still migrates to `.geminiDirect` (current code), not `.geminiCustom`.
- Rolling back to `.geminiDirect` leaves custom configuration intact (for quick switching).

### 4.8 Developer tooling & documentation

- Update `CodeMaps.md` §Key Components → AI to mention `GeminiEndpoints` descriptor and custom provider flow.
- Provide developer instructions in `docs/` (future doc) about running against a proxy during development (`ENABLE_INSECURE_GEMINI_CUSTOM=1` environment variable toggles local HTTP allowances).
- Add lint rule or unit check ensuring base URL validation covers edge cases (see §6).

---

## 5. Implementation Roadmap

| Phase | Scope | Key Deliverables | Testing & Sign-off |
|-------|-------|------------------|--------------------|
| **0. Prep & Flagging** | Add feature toggle plumbing (`UserDefaults` + hidden UI switch); update documentation scaffolding. | Toggle constant, developer defaults entry, doc skeleton. | Manual toggle verification. |
| **1. Gemini provider refactor** | Introduce `GeminiEndpoints`, refactor provider to consume descriptor, adjust tests/compilation. | `GeminiDirectProvider` constructor change, all call sites updated. | Unit tests for endpoint selection; regression on direct provider. |
| **2. Service & storage updates** | Extend `LLMProviderType`; create `GeminiCustomConfiguration`; adjust `LLMService` factory; Keychain wiring. | Codable migrations, provider factory, `providerName()` updates. | Unit tests covering enum encoding/decoding, provider factory returns correct descriptor. |
| **3. Validation utilities** | Implement URL validation helpers, edge-case handling, redaction helpers. | `GeminiURLValidator`, `URLComponents` extensions, developer toggle. | Unit tests for valid/invalid URLs, security cases. |
| **4. Settings UI** | Add custom provider card, base URL field, validation messaging, summary view. | `SettingsView` modifications, new view models as needed. | Snapshot/UI tests (where feasible) + manual QA. |
| **5. Onboarding & Test Connection** | Extend onboarding selection, integrate base URL step, update connection flow, capture analytics events. | Updated `OnboardingLLMSelectionView`, `LLMProviderSetupView`, `TestConnectionView`; new analytics calls. | End-to-end onboarding smoke test; ensure analytics payload redaction. |
| **6. Telemetry & logging** | Update `LLMLogger`, PostHog event dictionary, Sentry breadcrumbs; ensure base URL redaction. | Analytics dictionary updates, `LLMLogger` tests. | PostHog QA (console) + Sentry QA. |
| **7. QA & rollout** | Regression verification (analysis pipeline, timeline generation); finalize documentation. | QA checklist, release notes, docs updates. | Manual regression across provider types, automated pipeline run. |

Targeted timeline: 2–3 engineering weeks including QA buffer.

---

## 6. Testing Strategy

1. **Unit tests**
   - `GeminiURLValidatorTests`: HTTPS requirement, localhost override, disallowed query/userinfo.
   - `LLMProviderTypeTests`: encoding/decoding of `.geminiCustom`, migration from legacy data.
   - `GeminiEndpointsTests`: computed upload/generate URLs for direct vs. custom.
   - `GeminiLoggerRedactionTests`: ensure custom hostnames are redacted.
2. **Integration / smoke tests**
   - Run analysis batch using a mocked Gemini endpoint (local server returning canned responses) to assert parity with direct flow.
   - Onboarding flow UI test exercising custom provider (SwiftUI Snapshot/UI test if feasible).
3. **Manual QA checklist**
   - Configure Google-hosted Gemini → analyze batch → confirm timeline.
   - Switch to custom provider (use proxy) → run Test Connection → process batch.
   - Toggle back to direct provider without losing stored custom config.
   - Validate analytics stream (PostHog debug live feed) for new events, ensuring hostnames are hashed.
4. **Security review**
   - Validate that logs/Sentry/analytics never include raw URLs or API keys.
   - Confirm invalid base URLs are rejected before hitting network stack.

---

## 7. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Third-party endpoints deviate from Google’s path structure. | Upload or `generateContent` calls fail. | Document required path structure; consider exposing advanced overrides in configuration if demand arises. |
| Users paste HTTP URLs unintentionally. | Data sent insecurely. | Strict HTTPS validation with opt-in developer override; highlight error states prominently. |
| Custom hostnames leak via analytics/logging. | Privacy concern. | Redact/Hash hostnames before telemetry; extend log redaction to include custom endpoints. |
| Increased support load from misconfigured proxies. | Operational overhead. | Provide clear failure messaging, link to documentation, add "Reset to Google-hosted" button for quick recovery. |
| Regression risk in existing Gemini flow due to refactor. | Core feature breakage. | Maintain end-to-end smoke tests, keep default descriptor identical, ship behind feature flag until fully vetted. |

---

## 8. Appendix

### 8.1 Sequence diagram (aligned with `CodeMaps.md` §AI Processing Pipeline)

```
User → SettingsView → LLMProviderSetupView → GeminiURLValidator
   → UserDefaults (GeminiCustomConfiguration)
   → KeychainManager (gemini-custom key)
   → LLMService
   → GeminiProvider (with GeminiEndpoints)
   → URLSession (custom base upload/generate)
   → StorageManager.llm_calls / AnalyticsService
   → Timeline UI
```

### 8.2 Pseudocode: provider instantiation

```swift
switch providerType {
case .geminiDirect:
    guard let apiKey = KeychainManager.shared.retrieve(for: "gemini"), !apiKey.isEmpty else {
        throw ProviderError.missingAPIKey
    }
    return GeminiProvider(apiKey: apiKey,
                          preference: GeminiModelPreference.load(),
                          endpoints: .googleHosted)

case .geminiCustom(let config):
    guard let apiKey = KeychainManager.shared.retrieve(for: "gemini-custom"), !apiKey.isEmpty else {
        throw ProviderError.missingAPIKey
    }
    return GeminiProvider(apiKey: apiKey,
                          preference: GeminiModelPreference.load(),
                          endpoints: .custom(baseURL: config.baseURL),
                          label: config.label)
// ...
}
```

---

**Ready for engineering review.** This proposal preserves the existing Gemini integration’s reliability while providing an extensible, secure path to custom-hosted endpoints, with clear phases, validation rules, and telemetry updates to guide implementation.
