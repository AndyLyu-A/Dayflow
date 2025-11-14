# Dayflow CodeMaps

> **A comprehensive guide to understanding the Dayflow project structure, architecture, and key components.**

---

## Table of Contents

1. [Project Purpose](#project-purpose)
2. [Key Features](#key-features)
3. [Tech Stack](#tech-stack)
4. [Architecture Overview](#architecture-overview)
5. [Directory Structure](#directory-structure)
6. [Key Components](#key-components)
7. [Data Flow](#data-flow)
8. [Database Schema](#database-schema)
9. [AI Processing Pipeline](#ai-processing-pipeline)
10. [Development Guide](#development-guide)

---

## Project Purpose

**Dayflow** is a native macOS application that automatically captures your screen activity and transforms it into an intelligent, searchable timeline of your day.

### What It Does
- **Passive Recording**: Captures screen at 1 FPS (frame per second) continuously
- **AI Analysis**: Processes footage every 15 minutes using AI to understand activities
- **Timeline Generation**: Creates a visual timeline with activity cards, summaries, and insights
- **Privacy-First**: Users control their data and choose between cloud (Gemini) or local AI providers

### Use Cases
- Track how you actually spend time (not just calendar entries)
- Review your workday retrospectively
- Identify distractions and productivity patterns
- Generate automatic work logs
- Build awareness of time usage

### Design Philosophy
- **Ownership & Privacy**: You control the data, you choose the AI provider, everything can stay local
- **Lightweight**: ~25MB app size, ~100MB RAM, <1% CPU usage
- **Calm Assistant**: Respectful of attention, transparent about data collection, easy to control
- **Open Source**: MIT licensed for complete transparency

---

## Key Features

### Core Features
- ✅ **Automatic Timeline** - Visual timeline of your day with concise activity summaries
- ✅ **1 FPS Recording** - Minimal CPU/storage impact while maintaining context
- ✅ **15-Minute Analysis** - Timely updates without overwhelming processing
- ✅ **Timelapse Playback** - Watch compressed videos of your activities
- ✅ **Auto Storage Cleanup** - Removes old recordings after 3 days (configurable)
- ✅ **Distraction Highlights** - Identifies when you went off-task
- ✅ **Native SwiftUI** - Beautiful, native macOS experience
- ✅ **Auto-Updates** - Sparkle framework for seamless updates
- ✅ **URL Scheme Automation** - `dayflow://start-recording` and `dayflow://stop-recording`

### AI Provider Options
- **Gemini (Cloud)**: Direct API access, native video understanding, 2 LLM calls per batch
- **Local Models**: Ollama or LM Studio, fully offline, 33+ LLM calls per batch (frame-based analysis)
- **Dayflow Backend**: Optional hosted service (deprecated in favor of Gemini/Local)

### Coming Soon
- **Infinitely Customizable Dashboard** - Ask questions about your workday, track trends
- **Daily Journal** - Review highlights, reflect with prompts, add notes

---

## Tech Stack

### Languages & Frameworks
- **Swift** - Primary language
- **SwiftUI** - UI framework for native macOS 13+ experience
- **Objective-C** - Minimal usage for system integrations

### Apple Frameworks
- **ScreenCaptureKit** - High-performance screen recording (macOS 13+)
- **AVFoundation** - Video composition, export, and playback
- **AppKit** - Menu bar, window management, system integrations
- **CoreGraphics** - Display management and coordinate transformations

### Third-Party Dependencies (Swift Package Manager)
```swift
// Package.resolved shows:
- GRDB.swift (master branch) - SQLite database abstraction
- PostHog iOS (v3.31.0) - Privacy-focused analytics
- Sentry Cocoa (v8.56.2) - Error tracking and monitoring
- Sparkle (v2.7.1) - Automatic app updates
```

### AI & External Services
- **Google Gemini API** - Cloud-based video understanding and summarization
- **Ollama** - Local open-source LLM runtime
- **LM Studio** - Local model hosting and inference

### Build & Deployment
- **Xcode 15+** - IDE and build system
- **macOS 13+** - Minimum deployment target
- **DMG Distribution** - Standard macOS app distribution
- **Homebrew Cask** - Alternative installation method

---

## Architecture Overview

Dayflow follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                        UI Layer (SwiftUI)                    │
│  - MainView, SettingsView, TimelineViews, Onboarding        │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────┴───────────────────────────────┐
│                     Application Layer                        │
│  - AppState, AppDelegate, InactivityMonitor                  │
│  - CategoryStore, UpdaterManager, AnalyticsService           │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────┴───────────────────────────────┐
│                      Business Logic Layer                    │
│  Core/                                                        │
│  ├─ Recording/  - ScreenRecorder, StorageManager            │
│  ├─ Analysis/   - AnalysisManager                            │
│  ├─ AI/         - LLMService, Providers (Gemini, Ollama)    │
│  ├─ Security/   - KeychainManager                            │
│  └─ Net/        - FaviconService                             │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────┴───────────────────────────────┐
│                      Data Layer                              │
│  - GRDB (SQLite) - chunks, batches, timeline_cards          │
│  - File System - Video recordings, thumbnails               │
│  - Keychain - API keys and secrets                           │
│  - UserDefaults - Settings and preferences                   │
└─────────────────────────────────────────────────────────────┘
```

### Key Architectural Patterns

#### 1. State Management
- **AppState** (`@MainActor`): Global observable state for recording status
- **CategoryStore** (`@MainActor`): Observable store for timeline categories
- **UserDefaults**: Persistent settings (onboarding, preferences)
- **Keychain**: Secure storage for API keys

#### 2. Concurrency Model
- **Main Actor**: UI updates and user interactions
- **Recorder Queue**: Dedicated serial queue for screen recording (`DispatchQueue`)
- **Analysis Queue**: Utility QoS queue for batch processing
- **Task/async-await**: Modern Swift concurrency for API calls

#### 3. Protocol-Oriented Design
```swift
protocol StorageManaging: Sendable { ... }
protocol AnalysisManaging { ... }
protocol LLMServicing { ... }
protocol LLMProvider { ... }
```
Enables testability, dependency injection, and provider swapping.

#### 4. State Machine Pattern
**ScreenRecorder** uses explicit state machine:
```swift
enum RecorderState {
    case idle           // Not recording
    case starting       // Initiating stream
    case recording      // Active stream
    case finishing      // Cleaning up segment
    case paused         // System pause (sleep/lock)
}
```

---

## Directory Structure

```
Dayflow/
├── Dayflow/                          # Main Xcode project
│   ├── Dayflow.xcodeproj/           # Xcode project file
│   │   └── project.xcworkspace/
│   │       └── xcshareddata/swiftpm/
│   │           └── Package.resolved # Swift Package dependencies
│   ├── Dayflow/                     # App source code
│   │   ├── App/                     # App initialization & lifecycle
│   │   │   ├── DayflowApp.swift    # @main entry point, WindowGroup
│   │   │   ├── AppDelegate.swift   # AppKit delegate, Sparkle, menu bar
│   │   │   ├── AppState.swift      # Global observable state
│   │   │   ├── AppDeepLinkRouter.swift  # URL scheme handling
│   │   │   ├── InactivityMonitor.swift  # Idle detection
│   │   │   └── MainWindowContent.swift  # Window setup
│   │   │
│   │   ├── Core/                    # Business logic
│   │   │   ├── AI/                 # LLM abstraction & providers
│   │   │   │   ├── LLMService.swift          # Main service coordinator
│   │   │   │   ├── LLMProvider.swift         # Provider protocol
│   │   │   │   ├── GeminiDirectProvider.swift # Gemini implementation
│   │   │   │   ├── OllamaProvider.swift      # Ollama implementation
│   │   │   │   ├── DayflowBackendProvider.swift
│   │   │   │   ├── GeminiModelPreference.swift
│   │   │   │   ├── GeminiPromptPreferences.swift
│   │   │   │   ├── OllamaPromptPreferences.swift
│   │   │   │   ├── LocalModelPreset.swift
│   │   │   │   ├── LocalEndpointUtilities.swift
│   │   │   │   └── LLMLogger.swift
│   │   │   │
│   │   │   ├── Analysis/           # Batch processing
│   │   │   │   ├── AnalysisManager.swift  # Main analysis orchestrator
│   │   │   │   └── TimeParsing.swift      # Time utilities
│   │   │   │
│   │   │   ├── Recording/          # Screen capture & storage
│   │   │   │   ├── ScreenRecorder.swift           # 1 FPS capture engine
│   │   │   │   ├── StorageManager.swift           # DB + file persistence
│   │   │   │   ├── VideoProcessingService.swift   # Video manipulation
│   │   │   │   ├── ActiveDisplayTracker.swift     # Multi-display support
│   │   │   │   ├── TimelapseStorageManager.swift
│   │   │   │   └── StoragePreferences.swift
│   │   │   │
│   │   │   ├── Security/           # Keychain & secrets
│   │   │   │   └── KeychainManager.swift
│   │   │   │
│   │   │   ├── Net/                # Network utilities
│   │   │   │   └── FaviconService.swift
│   │   │   │
│   │   │   └── Thumbnails/         # Thumbnail generation
│   │   │       └── ThumbnailGenerator.swift
│   │   │
│   │   ├── Views/                   # SwiftUI views
│   │   │   ├── UI/                 # Main app UI
│   │   │   │   ├── MainView.swift              # Primary app view
│   │   │   │   ├── CanvasTimelineDataView.swift # Timeline rendering
│   │   │   │   ├── TimelineDataModels.swift    # View models
│   │   │   │   ├── SettingsView.swift
│   │   │   │   ├── DashboardView.swift
│   │   │   │   ├── JournalView.swift
│   │   │   │   ├── BugReportView.swift
│   │   │   │   ├── VideoPlayerModal.swift
│   │   │   │   ├── WhatsNewView.swift
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── Onboarding/        # First-run experience
│   │   │   │   ├── OnboardingFlow.swift
│   │   │   │   ├── OnboardingLLMSelectionView.swift
│   │   │   │   ├── VideoLaunchView.swift
│   │   │   │   └── ...
│   │   │   │
│   │   │   └── Components/        # Reusable UI components
│   │   │       ├── TimelineCardColorPicker.swift
│   │   │       ├── CategoryPickerView.swift
│   │   │       ├── DayflowButton.swift
│   │   │       └── ...
│   │   │
│   │   ├── Models/                  # Data models
│   │   │   ├── TimelineCategory.swift      # Category store & models
│   │   │   └── AnalysisModels.swift        # RecordingChunk, etc.
│   │   │
│   │   ├── System/                  # System integrations
│   │   │   ├── AnalyticsService.swift      # PostHog wrapper
│   │   │   ├── UpdaterManager.swift        # Sparkle updates
│   │   │   ├── StatusBarController.swift   # Menu bar
│   │   │   ├── MainWindowManager.swift
│   │   │   ├── HardwareInfo.swift
│   │   │   └── SilentUserDriver.swift
│   │   │
│   │   ├── Utilities/               # Helper utilities
│   │   │   ├── GeminiAPIHelper.swift
│   │   │   ├── DebugLogFormatter.swift
│   │   │   ├── SentryHelper.swift
│   │   │   ├── StoragePathMigrator.swift
│   │   │   ├── UserDefaultsMigrator.swift
│   │   │   └── Color+Luminance.swift
│   │   │
│   │   ├── Menu/                    # Menu bar UI
│   │   │   └── StatusMenuView.swift
│   │   │
│   │   ├── Assets.xcassets/         # Images, icons, colors
│   │   ├── Fonts/                   # Custom fonts
│   │   ├── Preview Content/         # SwiftUI previews
│   │   ├── Dayflow.entitlements    # App capabilities
│   │   ├── Info.plist              # App metadata
│   │   └── AnalyticsEventDictionary.md  # Analytics documentation
│   │
│   ├── DayflowTests/                # Unit tests
│   │   └── TimeParsingTests.swift
│   │
│   └── DayflowUITests/              # UI tests
│
├── docs/                            # Documentation & releases
│   ├── appcast.xml                 # Sparkle update feed
│   ├── images/                     # Screenshots, marketing
│   ├── assets/                     # Release assets
│   └── .nojekyll                   # GitHub Pages config
│
├── scripts/                         # Build & release automation
│   ├── release.sh                  # One-button release script
│   ├── release_dmg.sh              # DMG creation & notarization
│   ├── make_appcast.sh             # Generate Sparkle appcast
│   ├── update_appcast.sh           # Update appcast with new release
│   ├── sparkle_sign_from_keychain.sh
│   └── release.env.example         # Environment variables template
│
├── README.md                        # Project documentation
├── LICENSE                          # MIT license
├── .gitignore                       # Git ignore rules
└── formatted_prompt.txt             # Development prompt/context
```

### Data Storage Locations (User's Mac)

```
~/Library/Application Support/Dayflow/
├── recordings/                      # Video chunks (15s each)
│   └── chunk_TIMESTAMP.mp4
├── chunks.sqlite                    # Main database
├── chunks.sqlite-wal                # Write-ahead log
└── chunks.sqlite-shm                # Shared memory

# OR (if sandboxed):
~/Library/Containers/teleportlabs.com.Dayflow/Data/Library/Application Support/Dayflow/
```

---

## Key Components

### 1. ScreenRecorder (`Core/Recording/ScreenRecorder.swift`)

**Purpose**: Captures screen at 1 FPS and writes 15-second video chunks.

**Key Features**:
- State machine pattern (idle → starting → recording → finishing → paused)
- Display switching support (follows active display)
- Automatic recovery from transient errors (display disconnect, sleep)
- Power management (prevents sleep during recording)
- Breadcrumb logging for Sentry error tracking

**Recording Specs**:
- **Resolution**: ~1080p (maintains aspect ratio)
- **Frame Rate**: 1 FPS (intentionally low)
- **Chunk Duration**: 15 seconds per file
- **Codec**: H.264 baseline
- **Bitrate**: 2.5 Mbps

**State Transitions**:
```swift
idle ──start()──> starting ──makeStream()──> recording
                                                  │
recording ──stop()──> finishing ──> idle          │
                                                  │
recording ──sleep()──> paused ──wake()──> starting
```

**Core Methods**:
- `start()` - Initiates recording (respects wantsRecording flag)
- `stop()` - Gracefully stops recording
- `makeStream()` - Creates SCStream with retries
- `beginSegment()` - Starts new 15-second chunk
- `finishSegment()` - Finalizes chunk, registers in DB

**Integration**:
```swift
// Observes AppState.shared.isRecording
sub = AppState.shared.$isRecording
    .sink { [weak self] rec in
        self?.q.async {
            rec ? self?.start() : self?.stop()
        }
    }
```

### 2. StorageManager (`Core/Recording/StorageManager.swift`)

**Purpose**: Manages SQLite database and video file storage.

**Database Tables**:
```sql
-- Recording chunks (raw footage)
recording_chunks (
    id INTEGER PRIMARY KEY,
    start_ts INTEGER,           -- Unix timestamp
    end_ts INTEGER,
    file_url TEXT,
    status TEXT,                -- "pending", "completed", "failed"
    created_at TEXT
)

-- Analysis batches (15-min segments)
analysis_batches (
    id INTEGER PRIMARY KEY,
    start_ts INTEGER,
    end_ts INTEGER,
    status TEXT,                -- "pending", "processing", "completed", "failed"
    chunk_ids TEXT,             -- JSON array of chunk IDs
    created_at TEXT,
    updated_at TEXT
)

-- Timeline cards (UI presentation)
timeline_cards (
    id INTEGER PRIMARY KEY,
    batch_id INTEGER,
    start_timestamp TEXT,       -- ISO8601
    end_timestamp TEXT,
    category TEXT,
    subcategory TEXT,
    title TEXT,
    summary TEXT,
    detailed_summary TEXT,
    day TEXT,                   -- "YYYY-MM-DD" (4 AM boundary)
    distractions TEXT,          -- JSON array
    video_summary_url TEXT,
    other_video_summary_urls TEXT,
    app_sites TEXT,             -- JSON object
    created_at TEXT
)

-- Observations (granular transcripts)
observations (
    id INTEGER PRIMARY KEY,
    batch_id INTEGER,
    start_ts INTEGER,
    end_ts INTEGER,
    observation TEXT,           -- Frame-level description
    metadata TEXT,              -- JSON
    llm_model TEXT,
    created_at TEXT
)

-- LLM call logs (debugging/analytics)
llm_calls (
    id INTEGER PRIMARY KEY,
    batch_id INTEGER,
    call_group_id TEXT,
    attempt INTEGER,
    provider TEXT,              -- "gemini", "ollama"
    model TEXT,
    operation TEXT,             -- "transcribe", "generate_cards"
    status TEXT,                -- "success", "failure"
    latency_ms INTEGER,
    http_status INTEGER,
    request_method TEXT,
    error_message TEXT,
    created_at TEXT
)
```

**Key Operations**:
- `nextFileURL()` - Generate path for new chunk
- `registerChunk()` - Create pending chunk record
- `markChunkCompleted()` - Mark chunk as ready for analysis
- `fetchUnprocessedChunks()` - Get chunks not yet batched
- `saveBatch()` - Create analysis batch from chunks
- `saveTimelineCardShell()` - Insert timeline card
- `fetchTimelineCards(forDay:)` - Query cards by day

**4 AM Day Boundary Logic**:
```swift
// Days run from 4 AM to 4 AM (next day)
extension Date {
    func getDayInfoFor4AMBoundary() -> (dayString: String, startOfDay: Date, endOfDay: Date)
}
```

### 3. AnalysisManager (`Core/Analysis/AnalysisManager.swift`)

**Purpose**: Orchestrates batch creation and AI processing.

**Analysis Flow**:
```
1. Timer fires every 60 seconds (checkInterval)
2. Query unprocessed chunks older than 24 hours (maxLookback)
3. Group chunks into 15-minute batches (targetBatchDuration)
4. For each batch:
   a. Create batch record in DB
   b. Call LLMService.processBatch()
   c. Update batch status
   d. Save timeline cards
5. Repeat for all pending batches
```

**Key Methods**:
- `startAnalysisJob()` - Start 60-second timer
- `triggerAnalysisNow()` - Force immediate check
- `processRecordings()` - Main batch processing logic
- `reprocessDay()` - Re-analyze specific day (dev tool)

**Batch Lifecycle**:
```
pending → processing → completed
                    └─> failed
```

### 4. LLMService (`Core/AI/LLMService.swift`)

**Purpose**: Abstract AI provider selection and batch processing.

**Provider Selection**:
```swift
private var providerType: LLMProviderType {
    // Read from UserDefaults "llmProviderType"
    // Returns: .geminiDirect, .ollamaLocal, .dayflowBackend
}

private var provider: LLMProvider? {
    switch providerType {
    case .geminiDirect:
        return GeminiDirectProvider(apiKey: ...)
    case .ollamaLocal(let endpoint):
        return OllamaProvider(endpoint: endpoint)
    case .dayflowBackend(let endpoint):
        return DayflowBackendProvider(token: ...)
    }
}
```

**Processing Flow**:
```swift
func processBatch(_ batchId: Int64, completion: (Result<ProcessedBatchResult, Error>) -> Void)
    1. Fetch chunk files for batch
    2. Combine into single video (AVMutableComposition)
    3. Export to temp file
    4. Call provider.processVideoWithCategories()
    5. Save timeline cards to DB
    6. Return card IDs
```

### 5. GeminiDirectProvider (`Core/AI/GeminiDirectProvider.swift`)

**Purpose**: Implement Gemini API video understanding.

**API Flow (2 LLM Calls)**:
```
1. UPLOAD VIDEO
   POST https://generativelanguage.googleapis.com/upload/v1beta/files
   → Returns file URI

2. GENERATE CONTENT
   POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
   Body: {
       "contents": [{
           "parts": [
               {"text": "{system prompt + categories}"},
               {"fileData": {"mimeType": "video/mp4", "fileUri": "{uri}"}}
           ]
       }]
   }
   → Returns JSON with timeline cards
```

**Model Cascade**:
```swift
// Try models in order: exp-0827 → flash-8b → flash-1.5 → pro-1.5
private var modelRunState: ModelRunState
```

**Retry Logic**:
- Capacity errors (403, 429, 503) → try next model
- Max 3 attempts per model
- Exponential backoff on transient errors

**Response Parsing**:
```swift
struct GeminiResponse: Decodable {
    let timeline_cards: [ActivityCardData]
}

struct ActivityCardData {
    let startTime: String       // "2025-01-15T14:30:00Z"
    let endTime: String
    let category: String
    let title: String
    let summary: String
    let detailedSummary: String
    let distractions: [DistractionData]?
    let appSites: AppSitesData?
}
```

### 6. OllamaProvider (`Core/AI/OllamaProvider.swift`)

**Purpose**: Implement local model inference via Ollama/LM Studio.

**API Flow (33+ LLM Calls per batch)**:
```
1. EXTRACT FRAMES (30 frames from video)
   - Sample evenly across duration
   - Convert to JPEG, base64 encode

2. DESCRIBE FRAMES (30 LLM calls)
   For each frame:
     POST http://localhost:11434/api/chat
     Model: llava:13b-v1.6 (or user's choice)
     → Returns activity description

3. MERGE DESCRIPTIONS (1 LLM call)
   Combine 30 observations into timeline segments

4. GENERATE TITLE (1 LLM call)
   Create concise title for each segment

5. CHECK MERGE (1 LLM call)
   Determine if segments should be combined

6. MERGE CARDS (1 LLM call, if needed)
   Combine similar consecutive cards
```

**Local Model Presets**:
```swift
enum LocalModelPreset {
    case llava13b       // Best quality, slower
    case llava7b        // Balanced
    case llamaVision    // Experimental
    case custom(String) // User-specified
}
```

### 7. CategoryStore (`Models/TimelineCategory.swift`)

**Purpose**: Manage user-defined timeline categories.

**Data Model**:
```swift
struct TimelineCategory {
    var id: UUID
    var name: String            // e.g., "Deep Work", "Meetings"
    var colorHex: String        // "#4F46E5"
    var details: String         // Description for AI
    var order: Int
    var isSystem: Bool          // Can't delete
    var isIdle: Bool            // Special "Idle" category
    var isNew: Bool             // Just created
    var createdAt: Date
    var updatedAt: Date
}
```

**Default Categories**:
```swift
static let defaultCategories = [
    TimelineCategory(name: "Deep Work", colorHex: "#4F46E5", ...),
    TimelineCategory(name: "Shallow Work", colorHex: "#06B6D4", ...),
    TimelineCategory(name: "Meetings", colorHex: "#8B5CF6", ...),
    TimelineCategory(name: "Breaks", colorHex: "#F97316", ...),
    TimelineCategory(name: "Idle", colorHex: "#9CA3AF", isIdle: true, ...)
]
```

**LLM Integration**:
```swift
func snapshotForLLM() -> [LLMCategoryDescriptor] {
    // Converts categories to format AI providers understand
    // Includes category name, description, isIdle flag
}
```

### 8. MainView (`Views/UI/MainView.swift`)

**Purpose**: Primary app UI with sidebar, timeline, and controls.

**Layout Structure**:
```
┌──────────────────────────────────────────────────────┐
│ Logo     │  Date Navigation    Recording Toggle      │
│          │  ◀ Today, Nov 14 ▶   ● Record            │
│          ├────────────────────────────────────────   │
│ Sidebar  │  [Category Chips]                         │
│  ●       │  ┌─────────────────────┬────────────────┐│
│  ○       │  │                     │                ││
│  ○       │  │   Timeline Canvas   │  Activity      ││
│  ○       │  │   (4 AM - 4 AM)     │  Detail Panel  ││
│  ○       │  │                     │                ││
│          │  │                     │                ││
│          │  └─────────────────────┴────────────────┘│
└──────────┴───────────────────────────────────────────┘
```

**State Management**:
```swift
@EnvironmentObject private var appState: AppState
@EnvironmentObject private var categoryStore: CategoryStore
@State private var selectedIcon: SidebarIcon = .timeline
@State private var selectedDate = Date()
@State private var selectedActivity: TimelineActivity? = nil
```

**Sidebar Icons**:
```swift
enum SidebarIcon: String, CaseIterable {
    case timeline
    case dashboard  // Coming soon
    case journal    // Coming soon
    case settings
    case bug        // Debug/feedback
}
```

### 9. CanvasTimelineDataView (`Views/UI/CanvasTimelineDataView.swift`)

**Purpose**: Render timeline with hour grid and activity cards.

**Canvas Configuration**:
```swift
static let hourHeight: CGFloat = 144          // 144px per hour
static let pixelsPerMinute: CGFloat = 2.4     // 2.4px = 1 minute
static let timeColumnWidth: CGFloat = 60
static let startHour: Int = 4                 // 4 AM baseline
static let endHour: Int = 28                  // 4 AM next day (24 hours)
```

**Activity Card Positioning**:
```swift
struct CanvasPositionedActivity {
    let yPosition: CGFloat       // Calculated from start time
    let height: CGFloat          // Based on duration
    let durationMinutes: Double
    // Card is positioned: yOffset = (hoursSince4AM * 144) + (minutes * 2.4)
}
```

**Data Flow**:
```
1. Load timeline cards from DB for selected day
2. Convert to TimelineActivity view models
3. Calculate Y position and height for each
4. Render in ScrollView with hour markers
5. Scroll to "now" indicator on initial load (if today)
```

### 10. OnboardingFlow (`Views/Onboarding/OnboardingFlow.swift`)

**Purpose**: First-run setup wizard.

**Onboarding Steps**:
```swift
enum Step: Int {
    case welcome = 0           // Hero video + tagline
    case howItWorks = 1        // Explanation
    case llmSelection = 2      // Choose Gemini vs Local
    case llmSetup = 3          // Configure provider
    case categories = 4        // Set up categories
    case screen = 5            // Request screen recording permission
    case completion = 6        // Welcome aboard!
}
```

**State Persistence**:
```swift
@AppStorage("onboardingStep") private var savedStepRawValue = 0
@AppStorage("didOnboard") private var didOnboard = false
@AppStorage("selectedLLMProvider") private var selectedProvider: String = "gemini"
```

**Analytics Tracking**:
```swift
// Each step logs:
AnalyticsService.shared.screen("onboarding_welcome")
AnalyticsService.shared.capture("onboarding_step_completed", ["step": "welcome"])
```

---

## Data Flow

### End-to-End Recording → Timeline Flow

```mermaid
graph TD
    A[User Enables Recording] --> B[AppState.isRecording = true]
    B --> C[ScreenRecorder.start]
    C --> D[SCStream captures at 1 FPS]
    D --> E[15-second chunks saved to disk]
    E --> F[StorageManager.registerChunk]
    F --> G[DB: recording_chunks status=completed]
    
    G --> H[AnalysisManager timer 60s]
    H --> I[Fetch unprocessed chunks]
    I --> J[Group into 15-min batches]
    J --> K[Create analysis_batch record]
    K --> L[LLMService.processBatch]
    
    L --> M{Provider?}
    M -->|Gemini| N[Upload video + Prompt]
    M -->|Ollama| O[Extract frames + Describe]
    
    N --> P[Parse JSON response]
    O --> P
    
    P --> Q[Save timeline_cards to DB]
    Q --> R[CanvasTimelineDataView loads cards]
    R --> S[User sees timeline updated]
    
    style B fill:#e1f5fe
    style F fill:#fff3e0
    style K fill:#f3e5f5
    style Q fill:#e8f5e9
    style S fill:#c8e6c9
```

### Detailed Component Interactions

#### 1. Recording Lifecycle
```
User Toggle (MainView)
    ↓
AppState.isRecording (Published)
    ↓
ScreenRecorder.$isRecording.sink
    ↓
q.async { start() or stop() }
    ↓
makeStream() → SCStream.startCapture()
    ↓
stream(_:didOutputSampleBuffer:of:) [1 FPS]
    ↓
AVAssetWriter appends sample
    ↓
Timer fires every 15s → finishSegment()
    ↓
StorageManager.markChunkCompleted(url)
    ↓
DB: INSERT INTO recording_chunks (...) VALUES (...)
```

#### 2. Analysis Lifecycle
```
AnalysisManager.startAnalysisJob()
    ↓
Timer.scheduledTimer(timeInterval: 60s)
    ↓
processRecordings()
    ↓
StorageManager.fetchUnprocessedChunks(olderThan: now - 24h)
    ↓
Group by 15-minute windows
    ↓
For each batch:
    StorageManager.saveBatch(startTs, endTs, chunkIds)
    ↓
    LLMService.processBatch(batchId)
    ↓
    Provider.processVideoWithCategories(videoData, categories)
    ↓
    Parse ActivityCardData[]
    ↓
    For each card:
        StorageManager.saveTimelineCardShell(batchId, card)
    ↓
    StorageManager.updateBatchStatus(batchId, "completed")
```

#### 3. UI Data Loading
```
CanvasTimelineDataView.onAppear
    ↓
loadActivities()
    ↓
StorageManager.fetchTimelineCards(forDay: day)
    ↓
Convert TimelineCard → TimelineActivity
    ↓
Calculate CanvasPositionedActivity (Y offset, height)
    ↓
@State positionedActivities updated
    ↓
SwiftUI re-renders timeline
    ↓
ScrollViewReader.scrollTo("hour-X") [if today]
```

---

## Database Schema

### Core Tables

#### recording_chunks
Stores raw 15-second video files.

| Column     | Type    | Description                          |
|------------|---------|--------------------------------------|
| id         | INTEGER | Primary key                          |
| start_ts   | INTEGER | Unix timestamp (start)               |
| end_ts     | INTEGER | Unix timestamp (end)                 |
| file_url   | TEXT    | File path to .mp4                    |
| status     | TEXT    | "pending", "completed", "failed"     |
| created_at | TEXT    | ISO8601 timestamp                    |

#### analysis_batches
Tracks 15-minute analysis segments.

| Column     | Type    | Description                          |
|------------|---------|--------------------------------------|
| id         | INTEGER | Primary key                          |
| start_ts   | INTEGER | Batch start (Unix)                   |
| end_ts     | INTEGER | Batch end (Unix)                     |
| status     | TEXT    | "pending", "processing", "completed" |
| chunk_ids  | TEXT    | JSON array: [1,2,3,4]                |
| created_at | TEXT    | ISO8601                              |
| updated_at | TEXT    | ISO8601                              |

#### timeline_cards
User-facing timeline entries.

| Column                   | Type    | Description                               |
|--------------------------|---------|-------------------------------------------|
| id                       | INTEGER | Primary key                               |
| batch_id                 | INTEGER | Foreign key → analysis_batches            |
| start_timestamp          | TEXT    | ISO8601 (e.g., "2025-01-15T14:30:00Z")   |
| end_timestamp            | TEXT    | ISO8601                                   |
| category                 | TEXT    | "Deep Work", "Meetings", etc.             |
| subcategory              | TEXT    | Optional sub-classification               |
| title                    | TEXT    | "Sprint Planning Meeting"                 |
| summary                  | TEXT    | "Discussed Q1 roadmap..."                 |
| detailed_summary         | TEXT    | Longer description                        |
| day                      | TEXT    | "YYYY-MM-DD" (4 AM boundary)              |
| distractions             | TEXT    | JSON array of distraction objects         |
| video_summary_url        | TEXT    | Path to timelapse video                   |
| other_video_summary_urls | TEXT    | JSON array (merged cards)                 |
| app_sites                | TEXT    | JSON: {"apps": [...], "websites": [...]}  |
| created_at               | TEXT    | ISO8601                                   |

#### observations
Granular frame-level transcripts (local providers).

| Column      | Type    | Description                          |
|-------------|---------|--------------------------------------|
| id          | INTEGER | Primary key                          |
| batch_id    | INTEGER | Foreign key → analysis_batches       |
| start_ts    | INTEGER | Frame/segment start                  |
| end_ts      | INTEGER | Frame/segment end                    |
| observation | TEXT    | "User is coding in VS Code..."       |
| metadata    | TEXT    | JSON: {"frame_index": 5}             |
| llm_model   | TEXT    | "llava:13b-v1.6"                     |
| created_at  | TEXT    | ISO8601                              |

#### llm_calls
Debugging/analytics for AI requests.

| Column         | Type    | Description                          |
|----------------|---------|--------------------------------------|
| id             | INTEGER | Primary key                          |
| batch_id       | INTEGER | Foreign key → analysis_batches       |
| call_group_id  | TEXT    | UUID for grouped calls               |
| attempt        | INTEGER | Retry attempt number                 |
| provider       | TEXT    | "gemini", "ollama"                   |
| model          | TEXT    | "gemini-1.5-flash", "llava:13b"      |
| operation      | TEXT    | "transcribe", "generate_cards"       |
| status         | TEXT    | "success", "failure"                 |
| latency_ms     | INTEGER | Request duration                     |
| http_status    | INTEGER | HTTP status code                     |
| request_method | TEXT    | "POST"                               |
| error_message  | TEXT    | Error details (if failed)            |
| created_at     | TEXT    | ISO8601                              |

### Data Relationships

```
analysis_batches (1) ──┬──> (N) timeline_cards
                       │
                       └──> (N) observations
                       │
                       └──> (N) llm_calls

recording_chunks ──(file reference)──> File System
timeline_cards ──(video_summary_url)──> File System
```

---

## AI Processing Pipeline

### Comparison: Gemini vs Local

| Aspect              | Gemini (Cloud)                      | Local (Ollama/LM Studio)                  |
|---------------------|-------------------------------------|-------------------------------------------|
| **LLM Calls**       | 2 calls per batch                   | 33+ calls per batch                       |
| **Latency**         | ~10-30 seconds                      | ~2-10 minutes (depending on hardware)     |
| **Privacy**         | Sends video to Google               | Fully offline, stays on device            |
| **Quality**         | Excellent (native video understanding) | Good (reconstructed from frames)          |
| **Cost**            | Pay-per-use (BYO API key)           | Free (hardware cost)                      |
| **Power**           | Low (just network)                  | High (GPU intensive)                      |
| **Setup**           | API key only                        | Install Ollama/LM Studio + download model |

### Gemini Processing Flow

```
1. VIDEO UPLOAD (Call #1)
   POST /upload/v1beta/files
   Input: Combined 15-min MP4 (~2-5 MB)
   Output: file URI (valid for 48 hours)
   Time: ~2-5 seconds

2. CONTENT GENERATION (Call #2)
   POST /v1beta/models/{model}:generateContent
   Input:
     - System prompt (instructions, categories)
     - Video file URI
   Output:
     {
       "timeline_cards": [
         {
           "startTime": "2025-01-15T14:30:00Z",
           "endTime": "2025-01-15T14:45:00Z",
           "category": "Deep Work",
           "title": "Code Review",
           "summary": "Reviewed pull requests...",
           "distractions": []
         }
       ]
     }
   Time: ~8-25 seconds

Total: ~10-30 seconds per 15-minute batch
```

### Local (Ollama) Processing Flow

```
1. FRAME EXTRACTION
   Use AVAssetImageGenerator
   Sample 30 frames evenly from 15-min video
   Convert each to JPEG, base64 encode
   Time: ~1-2 seconds

2. FRAME DESCRIPTIONS (30 calls)
   For each frame (index 0-29):
     POST http://localhost:11434/api/chat
     Body: {
       "model": "llava:13b-v1.6",
       "messages": [{
         "role": "user",
         "content": "Describe this screen in detail...",
         "images": ["base64_jpeg"]
       }],
       "stream": false
     }
     Output: "The user is viewing a code editor..."
   Time: ~3-10 seconds per frame = 90-300s total

3. MERGE OBSERVATIONS (1 call)
   POST /api/chat
   Input: All 30 observations concatenated
   Prompt: "Group these into activity segments..."
   Output: JSON array of activity segments
   Time: ~5-15 seconds

4. GENERATE TITLES (1 call per segment)
   For each segment:
     POST /api/chat
     Input: Segment observations
     Prompt: "Create a concise title..."
     Output: "Code Review Session"
   Time: ~2-5 seconds per segment

5. CHECK MERGE NEEDED (1 call)
   POST /api/chat
   Input: All segments
   Prompt: "Should any segments be merged?"
   Output: "yes" or "no"
   Time: ~2-5 seconds

6. MERGE CARDS (1 call, conditional)
   If merge needed:
     POST /api/chat
     Input: Segments to merge
     Prompt: "Combine these into one card..."
   Time: ~5-10 seconds

Total: ~2-10 minutes per 15-minute batch (hardware dependent)
```

### Prompt Engineering

Both providers receive:
- **Category Definitions**: User's custom categories with descriptions
- **Time Context**: Batch start/end timestamps
- **Output Format**: JSON schema for timeline cards
- **Special Instructions**: 
  - Prefer non-idle categories unless >50% idle time
  - Identify distractions (app switches, social media)
  - Extract app names and website URLs

Example Category Section (sent to AI):
```
USER CATEGORIES (choose exactly one label):
1. "Deep Work" — Focused coding, writing, or designing
2. "Shallow Work" — Email, admin tasks, light coordination
3. "Meetings" — Scheduled calls or collaborative sessions
4. "Breaks" — Rest, walks, personal browsing
5. "Idle" — Use when the user is idle for more than half of this period

Only use "Idle" when the user is idle for more than half of the timeframe. 
Otherwise pick the closest non-idle label.
Return the category exactly as written.
```

---

## Development Guide

### Prerequisites

1. **Xcode 15+** with Command Line Tools
2. **macOS 13+** (Ventura or later)
3. **Gemini API Key** (optional, for cloud AI)
   - Get at: https://ai.google.dev/gemini-api/docs/api-key
4. **Ollama** (optional, for local AI)
   - Install: `brew install ollama`
   - Download model: `ollama pull llava:13b-v1.6`

### Build from Source

```bash
# Clone repository
git clone https://github.com/JerryZLiu/Dayflow.git
cd Dayflow

# Open in Xcode
open Dayflow/Dayflow.xcodeproj

# Configure API Key (optional)
# In Xcode:
# Product → Scheme → Edit Scheme → Run → Arguments → Environment Variables
# Add: GEMINI_API_KEY = "your_key_here"

# Build and run
# Select "Dayflow" target, press Cmd+R
```

### Project Configuration

**Signing & Capabilities** (Dayflow.entitlements):
```xml
<key>com.apple.security.device.audio-input</key>
<true/>
<key>com.apple.security.device.camera</key>
<false/>
<key>com.apple.security.cs.allow-jit</key>
<true/>
```

**Info.plist** (Key permissions):
```xml
<key>NSScreenCaptureDescription</key>
<string>Dayflow records your screen to generate activity timelines.</string>
<key>NSCameraUsageDescription</key>
<string>Not used - required by ScreenCaptureKit framework.</string>
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>dayflow</string>
        </array>
    </dict>
</array>
```

### Common Development Tasks

#### Reset Onboarding
```swift
// In app menu: Command + Shift + R
// Or programmatically:
UserDefaults.standard.set(false, forKey: "didOnboard")
UserDefaults.standard.set(0, forKey: "onboardingStep")
```

#### View Recordings Folder
```swift
// From menu bar: "Open Recordings"
// Or directly:
open ~/Library/Application\ Support/Dayflow/recordings/
```

#### Query Database
```bash
# SQLite CLI
sqlite3 ~/Library/Application\ Support/Dayflow/chunks.sqlite

# Example queries:
SELECT COUNT(*) FROM recording_chunks;
SELECT * FROM analysis_batches ORDER BY created_at DESC LIMIT 5;
SELECT day, COUNT(*) FROM timeline_cards GROUP BY day;
```

#### Test Deep Link
```bash
# Start recording
open dayflow://start-recording

# Stop recording
open dayflow://stop-recording
```

#### Reprocess a Day
```swift
// In SettingsView → Developer Tools
// Or via AnalysisManager:
AnalysisManager.shared.reprocessDay("2025-01-15") { progress in
    print(progress)
} completion: { result in
    // Handle completion
}
```

### Testing

#### Unit Tests
```bash
# Run in Xcode: Cmd+U
# Or via command line:
xcodebuild test -scheme Dayflow -destination 'platform=macOS'
```

#### Manual Testing Checklist
- [ ] Onboarding completes successfully
- [ ] Screen recording starts and creates chunks
- [ ] Analysis generates timeline cards after 15 minutes
- [ ] Timeline displays correctly with cards
- [ ] Category filtering works
- [ ] Video playback opens correctly
- [ ] Settings save and persist
- [ ] Menu bar controls work (pause/resume/quit)
- [ ] Deep links trigger recording state changes

### Debugging Tips

**Enable Verbose Logging**:
```swift
// In ScreenRecorder.swift, change:
#if DEBUG
@inline(__always) func dbg(_ msg: @autoclosure () -> String) { print("[Recorder] \(msg())") }
#else
// Change to:
@inline(__always) func dbg(_ msg: @autoclosure () -> String) { print("[Recorder] \(msg())") }
```

**Common Issues**:

1. **Screen recording doesn't start**
   - Check System Settings → Privacy & Security → Screen Recording
   - Verify Dayflow is enabled

2. **No timeline cards appear**
   - Check analysis_batches table status
   - View LLM logs in llm_calls table
   - Verify API key in Keychain

3. **Crash on launch**
   - Check Sentry dashboard for error reports
   - Review Console.app for crash logs
   - Verify database integrity

4. **Memory/CPU high**
   - Check if multiple recorders are active
   - Verify cleanup timer is running
   - Review Instruments.app profiling

### Release Process

```bash
# 1. Update version in Xcode
# Target → General → Version/Build

# 2. Tag release
git tag -a v1.2.3 -m "Release 1.2.3"
git push origin v1.2.3

# 3. Build and notarize (requires Apple Developer account)
cd scripts
./release.sh

# 4. Creates:
# - Dayflow-1.2.3.dmg
# - Updated docs/appcast.xml
```

### Architecture Decisions

**Why 1 FPS?**
- Balance between context capture and resource usage
- 900 frames per 15-minute batch (manageable for AI)
- ~1-2 MB per minute of H.264 video

**Why 15-Second Chunks?**
- Limit blast radius if recording fails
- Enable incremental storage cleanup
- Match AVAssetWriter optimal segment size

**Why 15-Minute Analysis Batches?**
- Balance between timeliness and API efficiency
- Enough context for meaningful activity detection
- Aligns with typical work task duration

**Why 4 AM Day Boundary?**
- Most people are asleep at 4 AM
- Keeps late-night work in same "day"
- Avoids midnight day splits

**Why GRDB over Core Data?**
- Better performance for large datasets
- SQL gives fine-grained control
- Easier migration and debugging
- Thread-safe by design

---

## Summary

Dayflow is a sophisticated yet lightweight macOS application that demonstrates:

- **Modern Swift/SwiftUI Development**: Leverages latest concurrency, SwiftUI 4, and ScreenCaptureKit
- **Privacy-First Architecture**: Users control data and AI provider choice
- **Efficient Resource Usage**: 1 FPS capture, smart batching, automatic cleanup
- **Extensible AI Pipeline**: Protocol-oriented design allows easy provider additions
- **Production-Ready Monitoring**: Sentry error tracking, PostHog analytics, comprehensive logging

The codebase is well-structured with clear separation of concerns, making it maintainable and testable. The 4 AM day boundary and batch processing strategy are unique design choices that make sense for the use case.

For developers looking to contribute or understand the system, start with:
1. `DayflowApp.swift` - Entry point
2. `ScreenRecorder.swift` - Core recording engine
3. `LLMService.swift` - AI abstraction
4. `MainView.swift` - Primary UI

Happy coding! 🚀
