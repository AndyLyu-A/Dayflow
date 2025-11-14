# Gemini API Integration - Technical Audit

**Document Version:** 1.0  
**Date:** 2024  
**Purpose:** Document the current Gemini integration architecture for planning future base-URL-aware provider implementations.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Provider Selection & Configuration](#provider-selection--configuration)
4. [GeminiDirectProvider Implementation](#geminidirectprovider-implementation)
5. [Request Sequences & Data Flow](#request-sequences--data-flow)
6. [Retry Logic & Error Handling](#retry-logic--error-handling)
7. [Prompt System](#prompt-system)
8. [Data Persistence](#data-persistence)
9. [Analytics & Logging](#analytics--logging)
10. [UI Integration Points](#ui-integration-points)
11. [Extension Points for Base-URL Providers](#extension-points-for-base-url-providers)
12. [Code References](#code-references)

---

## Executive Summary

Dayflow's Gemini integration provides cloud-based AI video analysis through Google's Gemini API. The current implementation demonstrates a **well-abstracted provider pattern** that makes it feasible to add customizable base-URL providers with modest refactoring.

### Key Characteristics
- **Protocol-oriented design**: All providers implement `LLMProvider` protocol
- **Two-stage processing**: Video upload/transcription → Activity card generation
- **Robust retry logic**: Model fallback cascade (Pro → Flash → Flash Lite), exponential backoff, 503 recovery
- **Comprehensive logging**: Every API call tracked in SQLite `llm_calls` table with full request/response details
- **Flexible prompts**: User-customizable prompts with fallback to defaults
- **Secure storage**: API keys in Keychain, preferences in UserDefaults

### Current Limitations for Custom Endpoints
1. **Hardcoded Google endpoints** in `GeminiDirectProvider` (lines 10, 36)
2. **Provider type enum lacks endpoint parameter** in current `.geminiDirect` case
3. **No UI for endpoint configuration** in Gemini setup flow
4. **Upload flow assumes Google's resumable upload API** (non-standard)

---

## Architecture Overview

### LLM Abstraction Layer

```
┌─────────────────────────────────────────────────────────┐
│                    LLMService                            │
│  - Provider factory & selection logic                   │
│  - Batch processing orchestration                       │
│  - Error card generation                                │
└─────────────────┬───────────────────────────────────────┘
                  │
    ┌─────────────┴──────────────┬──────────────────────┐
    │                            │                      │
┌───▼───────────┐    ┌───────────▼────┐    ┌──────────▼──────┐
│ GeminiDirect  │    │ OllamaProvider │    │ DayflowBackend  │
│  Provider     │    │                │    │   Provider      │
└───────────────┘    └────────────────┘    └─────────────────┘
```

**Source:** `Core/AI/LLMService.swift` (lines 72-95)

All providers implement:
```swift
protocol LLMProvider {
    func transcribeVideo(videoData: Data, mimeType: String, prompt: String, 
                        batchStartTime: Date, videoDuration: TimeInterval, 
                        batchId: Int64?) async throws -> (observations: [Observation], log: LLMCall)
    
    func generateActivityCards(observations: [Observation], context: ActivityGenerationContext, 
                               batchId: Int64?) async throws -> (cards: [ActivityCardData], log: LLMCall)
}
```
**Source:** `Core/AI/LLMProvider.swift` (lines 8-11)

### Provider Selection Flow

```
UserDefaults["llmProviderType"] (JSON-encoded LLMProviderType)
    ↓
LLMService.providerType (computed property, lines 25-70)
    ↓
LLMService.provider (computed property, lines 72-95)
    ↓
Concrete provider instance (GeminiDirectProvider, OllamaProvider, etc.)
```

**Reference:** `CodeMaps.md` (lines 498-518)

---

## Provider Selection & Configuration

### LLMProviderType Enum

**Source:** `Core/AI/LLMProvider.swift` (lines 20-25)

```swift
enum LLMProviderType: Codable {
    case geminiDirect
    case dayflowBackend(endpoint: String = "https://api.dayflow.app")
    case ollamaLocal(endpoint: String = "http://localhost:11434")
    case chatGPTClaude  // Deprecated, migrated to geminiDirect
}
```

**Storage:**
- Encoded as JSON in `UserDefaults` key: `llmProviderType`
- Read/written in `SettingsView.swift` (line 1212, 1268-1270)
- Migration handled in `LLMService.swift` (lines 40-62) for deprecated providers

### Configuration Storage Locations

| Configuration Item | Storage Location | Key/Service Name | Access Pattern |
|-------------------|------------------|------------------|----------------|
| Provider Type | UserDefaults | `llmProviderType` | JSON-encoded enum |
| Gemini API Key | Keychain | `com.teleportlabs.dayflow.apikeys.gemini` | KeychainManager.shared.retrieve(for: "gemini") |
| Model Preference | UserDefaults | `geminiSelectedModel` | JSON-encoded GeminiModelPreference |
| Prompt Overrides | UserDefaults | `geminiPromptOverrides` | JSON-encoded GeminiPromptOverrides |

**Sources:**
- `Core/Security/KeychainManager.swift` (lines 16, 32)
- `Core/AI/GeminiModelPreference.swift` (line 31)
- `Core/AI/GeminiPromptPreferences.swift` (line 18)

### Factory Logic

**Source:** `Core/AI/LLMService.swift` (lines 72-95)

```swift
private var provider: LLMProvider? {
    let type = providerType
    
    switch type {
    case .geminiDirect:
        return makeGeminiProvider()  // Retrieves API key from Keychain
    case .dayflowBackend(let endpoint):
        // Uses token from Keychain
        return DayflowBackendProvider(token: token, endpoint: endpoint)
    case .ollamaLocal(let endpoint):
        return OllamaProvider(endpoint: endpoint)
    // ...
    }
}

private func makeGeminiProvider() -> LLMProvider? {
    if let apiKey = KeychainManager.shared.retrieve(for: "gemini"), !apiKey.isEmpty {
        let preference = GeminiModelPreference.load()
        return GeminiDirectProvider(apiKey: apiKey, preference: preference)
    } else {
        print("❌ Failed to retrieve Gemini API key from Keychain")
        return nil
    }
}
```

**Key Pattern:** Provider instantiation is lazy and happens at batch processing time, not at app launch.

---

## GeminiDirectProvider Implementation

### Core Endpoints

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 10, 35-37)

```swift
private let fileEndpoint = "https://generativelanguage.googleapis.com/upload/v1beta/files"

private func endpointForModel(_ model: GeminiModel) -> String {
    return "https://generativelanguage.googleapis.com/v1beta/models/\(model.rawValue):generateContent"
}
```

**⚠️ Limitation:** These are hardcoded strings. No constructor parameter for base URL.

### Model Fallback Cascade

**Source:** `Core/AI/GeminiModelPreference.swift` (lines 37-43)

```swift
var orderedModels: [GeminiModel] {
    switch primary {
    case .pro: return [.pro, .flash, .flashLite]      // Try all 3
    case .flash: return [.flash, .flashLite]          // Skip Pro
    case .flashLite: return [.flashLite]              // No fallback
    }
}
```

**Fallback Trigger:** HTTP status codes 403, 429, or 503
**Source:** `Core/AI/GeminiDirectProvider.swift` (line 13, 481-499)

```swift
private static let capacityErrorCodes: Set<Int> = [403, 429, 503]

// In retry loop:
if let nsError = error as NSError?,
   nsError.domain == "GeminiError",
   Self.capacityErrorCodes.contains(nsError.code),
   let transition = modelState.advance() {
    
    print("↘️ Downgrading to \(transition.to.rawValue) after \(nsError.code)")
    // Emit analytics event
    await AnalyticsService.shared.capture("llm_model_fallback", [...])
}
```

### API Helper for Connection Testing

**Source:** `Utilities/GeminiAPIHelper.swift` (lines 10-14, 34-175)

The `GeminiAPIHelper` class provides a standalone connection test that:
- Sends a simple prompt to `gemini-2.5-flash-lite:generateContent`
- Returns the response text or throws descriptive errors
- Logs all requests to `llm_calls` table via `LLMLogger`
- Used by `TestConnectionView` in Settings and Onboarding

---

## Request Sequences & Data Flow

### 1. Video Transcription (Observation Extraction)

**Pipeline:** `LLMService.processBatch` → `provider.transcribeVideo` → `geminiTranscribeRequest`

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 264-538)

#### Step 1: Upload Video

```
1. Save video data to temp file
2. Call uploadAndAwait(tempURL, mimeType, apiKey)
   a. uploadResumable(data, mimeType)  [Lines 1003-1091]
      - POST to fileEndpoint with X-Goog-Upload-Protocol: resumable
      - Returns X-Goog-Upload-URL
      - PUT video data to upload URL
      - Parse file URI from response
   b. Poll getFileStatus(fileURI) every 2s until state == "ACTIVE" [Lines 1093-1107]
      - Max wait time: 3 minutes
      - Retries entire upload+poll cycle up to 3 times
3. Return fileURI for transcription
```

**Retry Strategy:** 
- Upload retries on network errors (NSURLErrorNetworkConnectionLost, NSURLErrorTimedOut, etc.) - Lines 960-983
- Full cycle (upload + poll) retried up to 3 times - Lines 888-957

#### Step 2: Generate Transcription

**Source:** Lines 398-538

```
1. Prepare prompt with video duration and formatting instructions
2. Enter unified retry loop (max 6 attempts)
3. For each attempt:
   a. Call geminiTranscribeRequest(fileURI, prompt, model, attempt)
      - POST to model endpoint with file_data + text prompt
      - Use JSON schema for structured output (Array of {startTimestamp, endTimestamp, description})
      - 2-minute timeout
   b. Parse response into video transcripts
   c. Validate timestamps are within video duration (±2 min tolerance)
   d. Convert to Observation objects with Unix timestamps
   e. SUCCESS → Break loop
   f. ERROR → Check if capacity error (403/429/503)
      - If yes: Advance to next model in cascade
      - If no: Apply exponential backoff (2^attempt seconds)
4. Return observations and log
```

**Validation:** Lines 427-466
- Timestamps must be within video duration ± 2 minutes
- Must have at least one valid observation
- Invalid observations trigger retry with same model

**503 Recovery:** Lines 201-262
If Gemini streams partial JSON before failing with 503, the code attempts to salvage the first complete JSON object from the response body.

### 2. Activity Card Generation

**Pipeline:** `LLMService.processBatch` → `provider.generateActivityCards` → `geminiCardsRequest`

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 539-877)

#### Request Flow

```
1. Build comprehensive prompt with:
   - User categories (from CategoryStore)
   - Existing timeline cards (1-hour sliding window)
   - New observations
   - Custom prompt overrides (if any)
2. Enter unified retry loop (max 6 attempts)
3. For each attempt:
   a. Call geminiCardsRequest(prompt, model, attempt)
      - POST to model endpoint with text prompt only
      - Use JSON schema for ActivityCardData array
      - 2-minute timeout
   b. Parse response into ActivityCardData array
   c. Normalize categories (match user's category names)
   d. Validate:
      - Time coverage: New cards must cover all time in existing cards
      - Duration: Cards (except last) must be ≥10 minutes
   e. SUCCESS → Break loop
   f. VALIDATION ERROR → Enhance prompt with error details, retry
   g. API ERROR → Check capacity code, advance model or apply backoff
4. Return cards and log
```

**Sources:**
- Prompt construction: Lines 542-729
- Retry loop: Lines 731-877
- Validation: Lines 759-801

**Enhanced Prompt on Validation Failure:** Lines 772-801
If time coverage or duration validation fails, the prompt is augmented with specific error messages and requirements before retrying.

### 3. Batch Processing Orchestration

**Source:** `Core/AI/LLMService.swift` (lines 117-400)

```
1. Fetch batch info and chunk files
2. Combine video chunks into single composition (AVFoundation)
3. Export combined video to temp file
4. Transcribe video → Get observations
5. Fetch recent observations (1-hour sliding window)
6. Fetch existing timeline cards (1-hour sliding window)
7. Generate activity cards with context
8. Replace timeline cards in 1-hour window
9. Mark batch as "analyzed"
10. Emit analytics events
```

**Error Handling:** Lines 344-398
- On error, create an "error card" for the failed time period
- Replace any existing cards in that range with error card
- Still mark batch as "failed" but provide UI feedback

---

## Retry Logic & Error Handling

### Unified Retry Strategy

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 398-538 for transcribe, 731-877 for cards)

Both operations use a unified retry pattern:

```swift
let maxRetries = 6
var attempt = 0
var modelState = ModelRunState(models: modelPreference.orderedModels)

while attempt < maxRetries {
    do {
        // 1. Make API request
        // 2. Parse & validate response
        // 3. SUCCESS → break
    } catch {
        // 4. Classify error
        if capacityError && canFallback {
            modelState.advance()  // Try next model
            continue
        }
        
        let strategy = classifyError(error)
        if strategy == .noRetry || attempt >= maxRetries - 1 {
            throw error
        }
        
        // 5. Apply delay based on error type
        let delay = delayForStrategy(strategy, attempt: attempt)
        try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
    }
    attempt += 1
}
```

### Error Classification

**Source:** Lines 1260-1285

```swift
enum RetryStrategy: String {
    case noRetry         // Terminal errors (400, 401, 404, etc.)
    case immediate       // Not currently used
    case shortBackoff    // Network issues (exponential: 2^attempt seconds)
    case longBackoff     // Rate limits (429: 60s, 503: 30-60s)
    case enhancedPrompt  // Validation errors (1s delay, prompt refinement)
}

private func classifyError(_ error: Error) -> RetryStrategy {
    guard let nsError = error as NSError? else { return .noRetry }
    
    if nsError.domain == "GeminiError" {
        switch nsError.code {
        case 400, 401, 403, 404: return .noRetry
        case 429: return .longBackoff
        case 503: return .longBackoff
        case 500...599: return .shortBackoff
        // Validation errors (100, 101): handled separately
        default: return .shortBackoff
        }
    }
    // Network errors: shortBackoff
    // URLError domain: shortBackoff
    return .shortBackoff
}
```

**Delay Calculation:** Lines 1287-1310

```swift
private func delayForStrategy(_ strategy: RetryStrategy, attempt: Int) -> TimeInterval {
    switch strategy {
    case .immediate: return 0.0
    case .enhancedPrompt: return 1.0
    case .shortBackoff:
        // Exponential: 2^attempt seconds (capped at 32s)
        return min(pow(2.0, Double(attempt)), 32.0)
    case .longBackoff:
        // 60s for 429, 30-60s for 503
        return attempt == 0 ? 30.0 : 60.0
    case .noRetry: return 0.0
    }
}
```

### Model Fallback Logic

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 16-33, 481-499)

```swift
private struct ModelRunState {
    private let models: [GeminiModel]
    private(set) var index: Int = 0
    
    var current: GeminiModel {
        models[min(index, models.count - 1)]
    }
    
    mutating func advance() -> (from: GeminiModel, to: GeminiModel)? {
        guard index < models.count - 1 else { return nil }
        let fromModel = models[index]
        index += 1
        return (fromModel, models[index])
    }
}
```

**Usage Pattern:**
1. Start with user's preferred model (Pro, Flash, or Flash Lite)
2. On capacity error (403/429/503), advance to next cheaper model
3. Emit `llm_model_fallback` analytics event with reason
4. Continue retry loop with new model

**Reference:** `CodeMaps.md` (lines 533-558)

### 503 Recovery Mechanism

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 201-262)

Gemini sometimes streams a valid JSON response before terminating with HTTP 503. To handle this:

```swift
private func extractFirstJSONObject(from body: String) -> String? {
    // Parse character-by-character, tracking brace depth
    // Handle escaped quotes and strings correctly
    // Extract first complete {...} object
}

private func recover503CandidateText(_ data: Data) -> String? {
    guard let bodyString = String(data: data, encoding: .utf8) else { return nil }
    guard let objectString = extractFirstJSONObject(from: bodyString) else { return nil }
    // Parse JSON, extract candidates[0].content.parts[0].text
    return text
}
```

If 503 occurs, check for partial response and use it if valid (lines 1216-1244).

---

## Prompt System

### Architecture

```
Default Prompts (GeminiPromptDefaults)
    ↓
User Overrides (GeminiPromptOverrides) [optional]
    ↓
Composed Sections (GeminiPromptSections)
    ↓
Final Prompt (injected into request)
```

**Source:** `Core/AI/GeminiPromptPreferences.swift` (lines 40-176)

### Default Prompt Blocks

| Block | Purpose | Line Range |
|-------|---------|------------|
| `titleBlock` | Card title formatting rules and examples | 42-74 |
| `summaryBlock` | Card summary style guidelines | 76-117 |
| `detailedSummaryBlock` | Minute-by-minute timeline format | 119-157 |

**Key Principles:**
- Titles: Conversational, specific, 5-10 words (no vague/creative phrasing)
- Summaries: First-person without "I", 2-3 sentences, factual, no filler
- Detailed: Exact time ranges (H:MM AM/PM - H:MM AM/PM), all context switches

**Examples:**
```
Good title: "Debugged auth flow in React"
Bad title: "Early morning digital drift" (too vague/poetic)

Good summary: "Refactored the user auth module in React, added OAuth support. 
               Debugged CORS issues with the backend API for an hour."
Bad summary: "Kicked off the morning by diving into some design work..." (filler)

Good detailed: "7:00 AM - 7:30 AM writing notion doc
                7:30 AM - 7:35 AM responding to slack DMs
                7:35 AM - 7:38 AM scrolling x.com"
```

### Customization Mechanism

**Source:** `Core/AI/GeminiPromptPreferences.swift` (lines 3-39)

```swift
struct GeminiPromptOverrides: Codable, Equatable {
    var titleBlock: String?
    var summaryBlock: String?
    var detailedBlock: String?
}

enum GeminiPromptPreferences {
    static func load() -> GeminiPromptOverrides
    static func save(_ overrides: GeminiPromptOverrides)
    static func reset()  // Remove from UserDefaults
}

struct GeminiPromptSections {
    let title: String
    let summary: String
    let detailedSummary: String
    
    init(overrides: GeminiPromptOverrides) {
        // Use override if non-empty, else default
        self.title = compose(default: GeminiPromptDefaults.titleBlock, 
                            custom: overrides.titleBlock)
        // ... same for summary, detailedSummary
    }
}
```

**Storage:** UserDefaults key `geminiPromptOverrides` (JSON-encoded)

**UI Integration:** `Views/UI/SettingsView.swift` (lines 631-693)
- Toggle switches to enable/disable custom prompts
- TextEditor for each block
- "Reset to Dayflow defaults" button
- Live persistence on change (lines 228-237)

### Video Transcription Prompt

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 279-396)

The transcription prompt is **not customizable** and emphasizes:
1. **Video duration enforcement:** Timestamps must be within 00:00 to MM:SS
2. **Golden rule:** Aim for 3-5 segments per 15 minutes (fewer is better)
3. **Grouping by purpose:** Don't split brief interruptions
4. **Idle detection:** Note when screen stays unchanged for 5+ minutes

**Format:** JSON array of `{startTimestamp, endTimestamp, description}`

### Activity Card Generation Prompt

**Source:** `Core/AI/GeminiDirectProvider.swift` (lines 542-729)

Built dynamically from:
1. **Categories section** (lines 44-66): User's custom categories with descriptions
2. **Existing cards section**: Cards from 1-hour sliding window
3. **New observations section**: From current batch
4. **Custom prompt blocks**: GeminiPromptSections.title/summary/detailedSummary
5. **Output format**: JSON array schema for ActivityCardData

**Category Normalization:** Lines 69-99
After parsing, card categories are normalized to match user's exact category names (case-insensitive matching with fallback to first category).

---

## Data Persistence

### 1. Provider Selection

**Key:** `llmProviderType`  
**Storage:** UserDefaults  
**Format:** JSON-encoded `LLMProviderType` enum  
**Read:** `LLMService.providerType` (lines 25-70)  
**Write:** `SettingsView.completeProviderSwitch` (lines 1254-1296)

**Migration Logic:** `LLMService.swift` (lines 40-62)
- Deprecated `.chatGPTClaude` migrated to `.geminiDirect`
- Checks for Dayflow token, falls back to Gemini if missing

### 2. API Keys

**Service Name:** `com.teleportlabs.dayflow.apikeys.{provider}`  
**Storage:** macOS Keychain  
**Access:** `KeychainManager.shared`  
**Source:** `Core/Security/KeychainManager.swift`

```swift
func store(_ apiKey: String, for provider: String) -> Bool
func retrieve(for provider: String) -> String?
func delete(for provider: String) -> Bool
func exists(for provider: String) -> Bool
```

**Thread Safety:** All operations wrapped in serial DispatchQueue (line 17)  
**Accessibility:** `kSecAttrAccessibleWhenUnlocked` (line 48)

**Providers:**
- Gemini: `"gemini"` (used in lines 98, 829 in SettingsView)
- Dayflow: `"dayflow"` (used in line 44, 82 in LLMService)

### 3. Model Preferences

**Key:** `geminiSelectedModel`  
**Storage:** UserDefaults  
**Format:** JSON-encoded `GeminiModelPreference`  
**Source:** `Core/AI/GeminiModelPreference.swift` (lines 30-72)

```swift
struct GeminiModelPreference: Codable {
    let primary: GeminiModel  // .pro, .flash, or .flashLite
    
    static let default = GeminiModelPreference(primary: .pro)
    
    static func load() -> GeminiModelPreference
    func save()
}
```

**Usage:**
- Read at provider instantiation: `LLMService.makeGeminiProvider()` (line 99)
- Written from Settings: `SettingsView.persistGeminiModelSelection` (lines 1298-1309)
- Drives model cascade: `orderedModels` property determines fallback sequence

### 4. Prompt Overrides

**Key:** `geminiPromptOverrides`  
**Storage:** UserDefaults  
**Format:** JSON-encoded `GeminiPromptOverrides`  
**Source:** `Core/AI/GeminiPromptPreferences.swift` (lines 17-39)

```swift
struct GeminiPromptOverrides: Codable, Equatable {
    var titleBlock: String?        // If non-empty, overrides default
    var summaryBlock: String?
    var detailedBlock: String?
}

enum GeminiPromptPreferences {
    static func load() -> GeminiPromptOverrides
    static func save(_ overrides: GeminiPromptOverrides)
    static func reset()  // Removes key from UserDefaults
}
```

**UI Binding:** `SettingsView` (lines 49-56, 228-237)
- Toggle states: `useCustomGeminiTitlePrompt`, etc.
- Text contents: `geminiTitlePromptText`, etc.
- Auto-persists on any change via `.onChange` modifiers

### 5. Local Provider Settings

**Keys:** `llmLocalEngine`, `llmLocalBaseURL`, `llmLocalModelId`, `llmLocalAPIKey`  
**Storage:** UserDefaults (API key could be moved to Keychain for security)  
**Source:** `SettingsView.swift` (lines 67-86)

**Note:** These are for Ollama/LM Studio, not Gemini. Mentioned for completeness.

### 6. Database: llm_calls Table

**Table:** `llm_calls`  
**Purpose:** Log every LLM API request/response for debugging and analytics  
**Source:** `Core/Recording/StorageManager.swift` (lines 189-209, 1465-1496)

**Schema:**
```sql
CREATE TABLE llm_calls (
    id INTEGER PRIMARY KEY,
    batch_id INTEGER,
    call_group_id TEXT,      -- UUID for grouped retries
    attempt INTEGER,          -- 1, 2, 3...
    provider TEXT,            -- "gemini", "ollama", "dayflow"
    model TEXT,               -- "gemini-2.5-pro", etc.
    operation TEXT,           -- "transcribe", "generate_activity_cards", "test_connection"
    status TEXT,              -- "success", "failure"
    latency_ms INTEGER,
    http_status INTEGER,
    request_method TEXT,      -- "POST"
    request_url TEXT,         -- Sanitized (API keys redacted)
    request_headers TEXT,     -- JSON
    request_body TEXT,        -- Full prompt/payload
    response_headers TEXT,    -- JSON
    response_body TEXT,       -- Full response or error
    error_domain TEXT,
    error_code INTEGER,
    error_message TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
)
```

**Logging:** `Core/AI/LLMLogger.swift` (lines 30-100)
```swift
static func logSuccess(ctx: LLMCallContext, http: LLMHTTPInfo, finishedAt: Date)
static func logFailure(ctx: LLMCallContext, http: LLMHTTPInfo?, finishedAt: Date, 
                       errorDomain: String?, errorCode: Int?, errorMessage: String?)
```

**Privacy:** API keys and sensitive headers are **redacted** before logging (lines 102-126)

**Insert:** `StorageManager.insertLLMCall` (lines 1465-1496)

**Analytics:** Each log also emits a `llm_api_call` event to PostHog (lines 36-71)

---

## Analytics & Logging

### PostHog Integration

**Source:** `System/AnalyticsService.swift`  
**Setup:** `AppDelegate` initializes at launch with API key and host  
**Opt-in:** Default ON, user-controllable in Settings (line 27-38)

**Key Events:**

| Event Name | Trigger | Properties | Source |
|------------|---------|------------|--------|
| `llm_api_call` | Every LLM request | provider, model, latency_ms, outcome, operation, batch_id, error_code | LLMLogger (lines 36-71) |
| `llm_model_fallback` | Model downgrade | provider, operation, from_model, to_model, reason, batch_id | GeminiDirectProvider (lines 489-498, 822-831) |
| `analysis_batch_started` | Batch processing begins | batch_id, total_duration_seconds, llm_provider | LLMService (line 134-138) |
| `analysis_batch_completed` | Batch succeeds | batch_id, cards_generated, processing_duration_seconds, llm_provider | LLMService (lines 335-340) |
| `analysis_batch_failed` | Batch fails | batch_id, error_message, processing_duration_seconds, llm_provider | LLMService (lines 351-356) |
| `provider_setup_completed` | Provider configured | provider, model_id (for local), has_api_key | SettingsView (line 1294) |
| `gemini_model_selected` | User changes model | source, model | SettingsView (lines 1303-1308) |

**Reference:** `CodeMaps.md` (lines 1073-1097)

### Console Logging

**Debug Prefixes:**
- `🔎 GEMINI DEBUG:` - Gemini-specific diagnostics (failure logging, curl commands)
- `🔄` - Retry attempts
- `✅` - Success
- `❌` - Errors
- `↘️` - Model fallback
- `⏳` - Delays
- `📤`/`📥` - Upload/response events

**Curl Command Generation:** Lines 146-182 (GeminiDirectProvider)
On failure, generates copy-pasteable curl command for manual testing (API key masked).

**Request Timing:** Lines 185-199 (GeminiDirectProvider)
Logs interval between requests to diagnose rate limit issues.

---

## UI Integration Points

### 1. Settings View

**File:** `Views/UI/SettingsView.swift`  
**Tab:** "Providers"

#### Current Configuration Card (lines 530-575)
- Shows active provider name
- Model preference (for Gemini)
- API key status
- "Edit configuration" button → Opens setup modal

#### Connection Health Card (lines 577-609)
- `TestConnectionView` for Gemini (lines 584-585)
- Uses `GeminiAPIHelper.testConnection(apiKey:)`
- Shows success/error messages

#### Provider Options Card (lines 611-621)
- Horizontal scrollable cards for switching providers
- Shows "gemini" and "ollama" options (Dayflow Pro filtered out)
- Each card shows current status if selected

#### Gemini Model Preference Card (lines 623-628)
- `GeminiModelSettingsCard` component
- Radio buttons for Pro / Flash / Flash Lite
- Saves via `persistGeminiModelSelection` (lines 1298-1309)

#### Gemini Prompt Customization Card (lines 630-693)
- Three collapsible sections: titles, summaries, detailed summaries
- Toggle to enable custom prompt
- TextEditor with live preview
- "Reset to Dayflow defaults" button
- Auto-persists changes (lines 228-237)

### 2. Onboarding Flow

**File:** `Views/Onboarding/LLMProviderSetupView.swift`  
**Entry Point:** Called from `OnboardingFlow` or Settings modal

#### For Gemini (lines 499-579):
1. **API Key Input** (APIKeyInputView)
   - Secure text field
   - "Get an API key" link to Google AI Studio
   - "Test & Continue" button
2. **Testing** (TestConnectionView)
   - Calls `GeminiAPIHelper.testConnection`
   - Shows progress spinner
   - Success → Enables "Next" button
3. **Complete Setup**
   - Saves API key to Keychain via `saveGeminiKey()` (lines 626-642)
   - Encodes provider type to UserDefaults
   - Calls `onComplete()` callback

#### For Ollama (lines 336-483):
1. **Engine Choice** (Ollama vs LM Studio vs Custom)
2. **Model Installation** (Terminal instructions for `ollama pull`)
3. **Endpoint Configuration** (default: `http://localhost:11434`)
4. **Testing** (LocalLLMTestView)

**Shared Components:**
- `SetupSidebarView` - Step navigation (lines 247-256)
- `APIKeyInputView` - Reusable secure input (lines 499-524)
- `TestConnectionView` - Reusable connection test (lines 565-579)

**Setup Completion:** Lines 716-737
- Persists provider type to UserDefaults
- Saves API key (Gemini → Keychain, Local → UserDefaults)
- Emits analytics events

### 3. Provider Card Components

**File:** `Views/Components/ProviderCardComponents.swift`  
Used in both Settings and Onboarding

**Features:**
- Badge display (RECOMMENDED, MOST PRIVATE, etc.)
- Feature list with checkmarks/warnings
- "Select" or "Currently selected" button states
- Custom status text (e.g., "Gemini 2.5 Pro")

---

## Extension Points for Base-URL Providers

### Goal
Enable users to use Gemini-compatible APIs with custom base URLs (e.g., self-hosted proxies, alternative providers).

### Required Changes

#### 1. Modify LLMProviderType Enum

**Current:** `Core/AI/LLMProvider.swift` (line 21)
```swift
case geminiDirect
```

**Option A - Add new case:**
```swift
case geminiDirect                                    // Google's endpoints (backward compat)
case geminiCustom(endpoint: String, uploadEndpoint: String?)  // Custom base URL
```

**Option B - Modify existing case:**
```swift
case geminiDirect(endpoint: String? = nil, uploadEndpoint: String? = nil)
// nil = use Google defaults
```

**Recommendation:** Option A preserves backward compatibility and allows different validation/UI flows.

#### 2. Update GeminiDirectProvider

**Current:** `Core/AI/GeminiDirectProvider.swift` (lines 10, 35-37)
```swift
private let fileEndpoint = "https://generativelanguage.googleapis.com/upload/v1beta/files"

private func endpointForModel(_ model: GeminiModel) -> String {
    return "https://generativelanguage.googleapis.com/v1beta/models/\(model.rawValue):generateContent"
}
```

**Proposed:**
```swift
private let baseEndpoint: String
private let uploadEndpoint: String

init(apiKey: String, preference: GeminiModelPreference = .default, 
     baseEndpoint: String? = nil, uploadEndpoint: String? = nil) {
    self.apiKey = apiKey
    self.modelPreference = preference
    self.baseEndpoint = baseEndpoint ?? "https://generativelanguage.googleapis.com/v1beta"
    self.uploadEndpoint = uploadEndpoint ?? "https://generativelanguage.googleapis.com/upload/v1beta/files"
}

private func endpointForModel(_ model: GeminiModel) -> String {
    return "\(baseEndpoint)/models/\(model.rawValue):generateContent"
}
```

**Note:** Upload endpoint may differ for custom providers - consider making resumable upload optional.

#### 3. Update LLMService Factory

**Current:** `Core/AI/LLMService.swift` (lines 97-104)
```swift
private func makeGeminiProvider() -> LLMProvider? {
    if let apiKey = KeychainManager.shared.retrieve(for: "gemini"), !apiKey.isEmpty {
        let preference = GeminiModelPreference.load()
        return GeminiDirectProvider(apiKey: apiKey, preference: preference)
    }
    return nil
}
```

**Proposed:**
```swift
private func makeGeminiProvider(baseEndpoint: String? = nil, uploadEndpoint: String? = nil) -> LLMProvider? {
    if let apiKey = KeychainManager.shared.retrieve(for: "gemini"), !apiKey.isEmpty {
        let preference = GeminiModelPreference.load()
        return GeminiDirectProvider(apiKey: apiKey, preference: preference,
                                   baseEndpoint: baseEndpoint, uploadEndpoint: uploadEndpoint)
    }
    return nil
}

private var provider: LLMProvider? {
    switch providerType {
    case .geminiDirect:
        return makeGeminiProvider()
    case .geminiCustom(let endpoint, let uploadEndpoint):
        return makeGeminiProvider(baseEndpoint: endpoint, uploadEndpoint: uploadEndpoint)
    // ...
    }
}
```

#### 4. Add Persistence Keys

**New UserDefaults Keys:**
- `geminiCustomBaseURL` - Main API endpoint
- `geminiCustomUploadURL` - Upload endpoint (optional)

**Example Storage:**
```swift
enum GeminiEndpointPreference {
    private static let baseKey = "geminiCustomBaseURL"
    private static let uploadKey = "geminiCustomUploadURL"
    
    static func load() -> (base: String?, upload: String?) {
        let base = UserDefaults.standard.string(forKey: baseKey)
        let upload = UserDefaults.standard.string(forKey: uploadKey)
        return (base, upload)
    }
    
    static func save(base: String?, upload: String?) {
        if let base = base {
            UserDefaults.standard.set(base, forKey: baseKey)
        } else {
            UserDefaults.standard.removeObject(forKey: baseKey)
        }
        // Similar for upload
    }
}
```

#### 5. UI Changes

**Settings View (ProviderSummary):**  
Lines 816-834

Add endpoint display:
```swift
case "gemini":
    summaryRow(label: "Model preference", value: selectedGeminiModel.displayName)
    summaryRow(label: "API key", value: KeychainManager.shared.retrieve(for: "gemini") != nil ? "Stored" : "Not set")
    // NEW:
    if let (base, _) = GeminiEndpointPreference.load(), let base = base {
        summaryRow(label: "Custom endpoint", value: base)
    } else {
        summaryRow(label: "Endpoint", value: "Google Cloud (default)")
    }
```

**Onboarding Flow:**  
Add new step after API Key Input:

```swift
case .endpointConfiguration:
    VStack(alignment: .leading, spacing: 20) {
        Text("API Endpoint (Optional)")
            .font(.custom("Nunito", size: 24))
            .fontWeight(.semibold)
        
        Text("Leave blank to use Google's Gemini API, or enter a custom endpoint for Gemini-compatible services.")
            .font(.custom("Nunito", size: 14))
        
        VStack(alignment: .leading, spacing: 12) {
            Text("Base URL")
                .font(.custom("Nunito", size: 13))
            TextField("https://generativelanguage.googleapis.com/v1beta", text: $customBaseURL)
                .textFieldStyle(.roundedBorder)
            
            Text("Upload URL (optional)")
                .font(.custom("Nunito", size: 13))
            TextField("https://generativelanguage.googleapis.com/upload/v1beta/files", text: $customUploadURL)
                .textFieldStyle(.roundedBorder)
        }
        
        HStack { Spacer(); nextButton }
    }
```

**Provider Card Badge:**  
Update card to show "BYOK + Custom Endpoint" badge when custom URL is set.

#### 6. Testing & Validation

**GeminiAPIHelper:**  
Lines 34-176

Update `testConnection` to accept optional `baseURL` parameter:
```swift
func testConnection(apiKey: String, baseURL: String? = nil) async throws -> String {
    let endpoint = baseURL ?? "https://generativelanguage.googleapis.com/v1beta"
    let url = URL(string: "\(endpoint)/models/gemini-2.5-flash-lite:generateContent?key=\(apiKey)")!
    // ... rest of implementation
}
```

**Test Flow:**
1. User enters custom endpoint
2. "Test Connection" validates endpoint is reachable
3. On success, save to UserDefaults
4. On failure, show error with curl command

#### 7. Analytics

**New Events:**
- `gemini_custom_endpoint_configured` (properties: base_url_domain, has_upload_url)
- `gemini_custom_endpoint_test` (properties: success, error_type)

#### 8. Migration

**Handle Existing Users:**  
If `llmProviderType` is `.geminiDirect`, check for presence of custom endpoint keys. If found, migrate to `.geminiCustom`.

### Code Structure Summary

**Files to Modify:**
1. ✏️ `Core/AI/LLMProvider.swift` - Add `.geminiCustom` case
2. ✏️ `Core/AI/GeminiDirectProvider.swift` - Add endpoint parameters to init
3. ✏️ `Core/AI/LLMService.swift` - Update factory logic
4. ✏️ `Utilities/GeminiAPIHelper.swift` - Add baseURL parameter
5. ✏️ `Views/UI/SettingsView.swift` - Display custom endpoint
6. ✏️ `Views/Onboarding/LLMProviderSetupView.swift` - Add endpoint config step

**New Files:**
7. ➕ `Core/AI/GeminiEndpointPreference.swift` - Persistence helper

**Dependencies:**
- No external dependencies required
- Standard UserDefaults and Keychain APIs
- AVFoundation and URLSession already in use

### Backward Compatibility

**Ensure:**
- Existing `.geminiDirect` users see no change
- Default to Google endpoints if custom endpoint is empty/nil
- Settings UI shows "Google Cloud (default)" when no custom endpoint
- Migration path from old to new provider type

### Security Considerations

1. **Validate URLs:** Ensure custom endpoints use HTTPS (or allow override for localhost)
2. **API Key Exposure:** Warn users that custom endpoints will receive their API key
3. **MITM Risk:** Document that custom endpoints must be trusted
4. **Logging:** Redact custom URLs in analytics (keep only domain)

---

## Code References

### Core Files

| File Path | Purpose | Key Lines |
|-----------|---------|-----------|
| `Core/AI/LLMProvider.swift` | Provider protocol & enum | 8-11 (protocol), 20-25 (enum) |
| `Core/AI/LLMService.swift` | Provider factory & batch orchestration | 72-95 (factory), 117-400 (batch processing) |
| `Core/AI/GeminiDirectProvider.swift` | Gemini API implementation | 10 (file endpoint), 36 (model endpoint), 264-538 (transcribe), 539-877 (cards) |
| `Core/AI/GeminiModelPreference.swift` | Model selection & fallback | 8-28 (enum), 37-54 (cascade) |
| `Core/AI/GeminiPromptPreferences.swift` | Prompt customization | 17-39 (storage), 41-157 (defaults) |
| `Core/AI/LLMLogger.swift` | Request/response logging | 30-72 (log functions), 74-100 (record creation) |
| `Core/Security/KeychainManager.swift` | API key storage | 22-54 (store), 59-123 (retrieve) |
| `Core/Recording/StorageManager.swift` | Database operations | 189-209 (LLMCallDBRecord), 1465-1496 (insertLLMCall) |
| `Utilities/GeminiAPIHelper.swift` | Connection testing | 34-176 (testConnection) |
| `System/AnalyticsService.swift` | Telemetry | 86-92 (capture), 124-130 (setPersonProperties) |

### UI Files

| File Path | Purpose | Key Lines |
|-----------|---------|-----------|
| `Views/UI/SettingsView.swift` | Provider management UI | 506-639 (providers tab), 641-693 (prompt customization), 1209-1296 (provider switching) |
| `Views/Onboarding/LLMProviderSetupView.swift` | Setup wizard | 182-329 (main view), 499-579 (Gemini steps), 716-737 (completion) |
| `Views/Onboarding/APIKeyInputView.swift` | Key input component | - |
| `Views/Onboarding/TestConnectionView.swift` | Connection test component | - |
| `Views/Components/ProviderCardComponents.swift` | Provider selection cards | - |

### Documentation

| File Path | Relevant Sections |
|-----------|------------------|
| `CodeMaps.md` | Lines 498-558 (LLMService), 1073-1097 (Analytics) |

---

## Summary of Findings

### ✅ Reusable Components

These are well-abstracted and don't need refactoring:

1. **LLMProvider protocol** - Clean abstraction, all providers implement same interface
2. **LLMService factory pattern** - Already handles multiple provider types with parameters
3. **KeychainManager** - Generic key-value storage, provider-agnostic
4. **LLMLogger** - Provider-agnostic logging with sanitization
5. **AnalyticsService** - Provider name is just a string property
6. **Retry logic pattern** - Reusable across providers (ModelRunState, error classification)
7. **Prompt customization system** - Can be extended to other providers (already has OllamaPromptPreferences)
8. **Database schema** - `llm_calls` table works for any provider
9. **UI components** - ProviderCard, TestConnectionView, APIKeyInputView are reusable

### ⚠️ Areas Needing Refactor for Base-URL Support

1. **Hardcoded endpoints in GeminiDirectProvider** (lines 10, 36)
   - **Impact:** Medium - Requires constructor changes
   - **Complexity:** Low - Simple parameter addition
   
2. **LLMProviderType enum lacks endpoint parameters** (line 21)
   - **Impact:** High - Affects serialization, persistence, factory logic
   - **Complexity:** Medium - Need to handle backward compatibility
   
3. **Upload flow assumes Google's resumable API** (lines 1003-1091)
   - **Impact:** High - Non-standard API, may not work with custom providers
   - **Complexity:** High - May need fallback to simple upload or make it configurable
   
4. **No UI for endpoint configuration** 
   - **Impact:** High - User-facing feature
   - **Complexity:** Medium - Add one onboarding step + settings display
   
5. **TestConnectionView hardcoded to Google endpoint**
   - **Impact:** Low - Can be parameterized easily
   - **Complexity:** Low

### 🔧 Coupling Assessment

**Low Coupling:**
- Provider instantiation happens at batch time, not app launch
- Settings and Onboarding don't know about provider internals
- Analytics and logging are provider-agnostic

**Medium Coupling:**
- Provider type enum is serialized to UserDefaults - adding cases requires migration
- GeminiAPIHelper duplicates endpoint strings - should share with provider

**High Coupling:**
- Upload flow is specific to Google's resumable upload API
- Prompt structure assumes Gemini's JSON schema response mode

### 🎯 Recommended Implementation Path

1. **Phase 1:** Add base URL parameters to GeminiDirectProvider without changing enum
   - Test with existing Google endpoints (no behavior change)
   
2. **Phase 2:** Add `.geminiCustom` case to LLMProviderType enum
   - Update factory logic in LLMService
   - Add persistence helpers
   
3. **Phase 3:** Update UI components
   - Settings: Display custom endpoint
   - Onboarding: Add endpoint config step
   
4. **Phase 4:** Update GeminiAPIHelper for custom endpoints
   - Parameterize test connection
   
5. **Phase 5:** Documentation & validation
   - Add warnings about custom endpoint security
   - Test with common Gemini-compatible services
   
6. **Phase 6 (Future):** Make upload flow optional/configurable
   - Some providers may not support resumable upload
   - Fallback to simple file upload

### 📊 Effort Estimate

- **Low effort:** 2-4 hours
  - Parameterize GeminiDirectProvider constructor
  - Update GeminiAPIHelper
  - Add persistence keys
  
- **Medium effort:** 1-2 days
  - Update LLMProviderType enum with migration
  - UI changes (Settings + Onboarding)
  - Testing & validation
  
- **High effort:** 3-5 days
  - Make upload flow optional/configurable
  - Comprehensive testing with multiple custom providers
  - Documentation & user warnings

**Total Estimate:** 2-3 days for basic custom endpoint support (Phases 1-4)

---

## Appendix: Key Decisions & Design Patterns

### Why Two Separate API Calls?

**Transcription** (`transcribeVideo`) and **Card Generation** (`generateActivityCards`) are separate because:

1. **Different inputs:** Transcription needs video file, cards need only text observations
2. **Reusability:** Cards are regenerated during 1-hour sliding window without re-transcribing
3. **Cost optimization:** Video uploads are expensive, text-only requests are cheap
4. **Partial retry:** If card generation fails, don't retry upload

**Source:** `CodeMaps.md` (lines 498-558)

### Why Sliding Window?

**1-hour sliding window** (lines 239-249 in LLMService) means:
- When processing a new batch, fetch observations from last hour
- Generate cards that may span multiple batches
- Replace old cards in that window with new unified cards
- **Benefit:** Smoother transitions, fewer card boundaries, better context

### Why Model Fallback Instead of Retry Same Model?

Capacity errors (403/429/503) indicate the model is overloaded. Retrying the same model wastes time. Falling back to a cheaper model (Pro → Flash → Flash Lite) increases success rate.

**Source:** `CodeMaps.md` (lines 533-558)

### Why Store Full Request/Response in Database?

**Benefits:**
1. **Debugging:** Reproduce exact inputs/outputs for failed requests
2. **Prompt engineering:** Analyze what works and what doesn't
3. **Cost tracking:** Monitor token usage
4. **User support:** Investigate user-reported issues without reproduction

**Privacy:** API keys and sensitive headers are redacted (lines 102-126 in LLMLogger)

### Why Keychain for API Keys?

- **Security:** Keychain is encrypted and protected by OS
- **Persistence:** Survives app reinstall (if iCloud Keychain enabled)
- **Access control:** Can be restricted by entitlements

**Alternative considered:** UserDefaults (rejected - not encrypted)

---

**End of Document**
