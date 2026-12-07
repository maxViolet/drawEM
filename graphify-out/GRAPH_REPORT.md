# Graph Report - drawEM  (2026-12-07)

## Corpus Check
- 434 files · ~188,792 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 12 file(s) not represented in the graph (top: (none) 9, .ico 1, .pubxml 1)

## Summary
- 4062 nodes · 11721 edges · 171 communities (144 shown, 27 thin omitted)
- Extraction: 84% EXTRACTED · 16% INFERRED · 0% AMBIGUOUS · INFERRED: 1864 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `238d949e`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- SettingsEditorTests
- StrokeRenderElement
- R4 release publishing roadmap
- JsonSettingsStoreTests
- GlobalShortcutAdapterTests
- Window
- v3 Step 6: Apply saved settings at runtime (task)
- Harness
- PlaySoundCommand
- system_windows
- SettingsViewModel
- DrawEM.App.Domain.Drawing
- Shortcut
- Theory
- .Window_BindsEveryFieldWithoutBindingErrors
- Fixture
- SoundChannelHost
- R4-07 Tray Updates Plan
- SlotViewModel
- ISoundPlayer
- LoggingSoundFailureReporter
- DrawEM.App.Domain.Settings
- ManagedSoundLibraryTests
- Fact
- ITrayHost
- Fixture
- List
- ScreenPoint
- DrawingModeInputGate
- Fixture
- SettingsSnapshot
- TrayApplication
- DrawEM.App.Application.Sound
- Fixture
- SoundChannelController
- SoundReference
- Harness
- SettingsEditor
- Rig
- EffectId
- Lottie Simple License
- .Evaluate
- GlobalShortcutAdapter
- ShortcutKey
- DrawEM.App.Infrastructure
- Harness
- v3 Step 8: Publish and verify on Windows (task)
- MediaVideoPlayer
- drawEM architecture
- S4-11 Stop Effects Through App Lifecycle (acceptance)
- RuntimeSettingsTests
- EffectSurfaceWindow
- SaveHarness
- ActionSlot
- .Save
- Step 2 Implementation Review
- SettingsJson
- .OnStartup
- JsonSettingsStore
- DrawEM.App.Presentation.Effects
- EffectChannelController
- ReleaseScriptsTests
- Mp4VideoValidator
- IntPtr
- S4-07 acceptance: stop effects when switching monitors
- MonitorBounds
- Win32MonitorBoundsSource
- Fixture
- R4-02 implementation plan
- VelopackPackageIdentityTests
- release-publishing/STEPS.md
- drawEM v4 Roadmap: Built-in Monitor and Cursor Effects
- drawEM v3 Roadmap: Drawing and Action Settings
- .RunFixtureAsync
- LayerDependencyTests.cs
- Settings Storage README
- Portable win-x64 ZIP
- SingleInstanceGuardTests
- ManagedSoundLibrary
- drawEM v4: out of scope
- IDisposable
- Action
- FEAT-005: Assisted E2E Runner
- DrawEM.Tests.csproj
- Mp4Probe
- NotifyIconTrayHost
- system_io
- UpdateController
- Sound Infrastructure README
- Stage 1 sound implementation plan
- FIX-006: Single Screen Edge
- Win32SessionInterruptionSource
- UiThemeState
- drawEM smoke test
- S4-09 Preview Draft Effects (acceptance)
- ResourceDictionary
- TrayMenuWindow
- GlobalShortcutAdapter
- S4-08 acceptance: choose effects in Settings
- ManualTimeProvider
- .Attach
- FEAT-009-effect-loop-and-limit/task.md
- Lottie built-in effects via SkiaSharp.Skottie
- R4-06 Velopack Installer Plan
- drawEM README
- Steps
- ICursorPositionSource
- VideoValidationResult
- FEAT-011-glass-ui/plan.md
- SettingsErrorCode
- DrawingStyle
- .Place
- .Run
- OverlayWindow
- StrokeSmoothing
- S4-03 Acceptance Criteria
- SoundId
- Show visual effects (Loop, Max length)
- .CreatePieces
- LottieFrameLoopTests
- KeyboardHookEvents
- RenderLagHarness tool
- Func
- InstanceActivationTests
- FakePicker
- CLAUDE.md graphify rules
- TrayMenuCommand
- NativeFunctionBridgeRuleTests
- DrawEM.App.Presentation.Sound
- ITrayHost / NotifyIconTrayHost update item
- v5/README.md
- SoundReference
- Sound presentation placeholder README
- S4-12 Acceptance: Publish and Verify on Windows
- LoggingEffectFailureReporter
- LoggingUpdateFailureReporter
- EffectMonitorGuard
- .RunAll
- .Load
- WidthBox
- Product contract
- DllImport
- step-04-video-controls-and-lifecycle/task.md
- App
- GlassBackdropTests.cs
- SamplingEditor
- step-05-video-publish/task.md
- Win32DisplayChangeSource
- EffectSurfaceHost
- FakePlayback
- .BoundaryCrossing_RequiresShortcutReleaseBeforeDrawingAgain
- RecordingEffectSurface
- system_runtime_interopservices
- ErrorsText
- step-03-fullscreen-video-playback/acceptance.md
- %LOCALAPPDATA%\drawEM settings directory
- drawEM v5: fullscreen video
- graphify knowledge-graph usage rules
- drawEM v4 out-of-scope task list
- Sound Presentation Placeholder
- v5 / S5-01: prove MP4 playback and choose supported profiles
- step-02-video-action-and-library/acceptance.md
- v5 / S5-02: add video actions and managed imports
- v5 / S5-03: play video fullscreen on the active monitor
- ShortcutCaptureRejection
- ShortcutKeyKind
- .WindowProcedure
- graphify
- playback-spike.md

## God Nodes (most connected - your core abstractions)
1. `ScreenPoint` - 153 edges
2. `SettingsSnapshot` - 74 edges
3. `GlobalShortcutAdapter` - 73 edges
4. `DrawingSessionController` - 71 edges
5. `SettingsViewModel` - 67 edges
6. `Harness` - 66 edges
7. `EffectId` - 65 edges
8. `MonitorBounds` - 64 edges
9. `SaveHarness` - 64 edges
10. `DrawEM.App.Domain.Drawing` - 63 edges

## Surprising Connections (you probably didn't know these)
- `Previous behavior` --references--> `StrokeRenderElement`  [INFERRED]
  docs/v4/out-of-scope/FEAT-012-bezier-smoothing/task.md → src/DrawEM.App/Presentation/Drawing/StrokeRenderElement.cs
- `v4 / FEAT-009: implementation plan` --references--> `StartEffectCommand`  [INFERRED]
  docs/v4/out-of-scope/FEAT-009-effect-loop-and-limit/plan.md → src/DrawEM.App/Application/Effects/StartEffectCommand.cs
- `Evidence` --references--> `IEffectSampler`  [INFERRED]
  docs/v4/out-of-scope/FEAT-009-effect-loop-and-limit/acceptance.md → src/DrawEM.App/Application/Settings/IEffectSampler.cs
- `Automated tests` --references--> `Unreadable`  [INFERRED]
  docs/v5/step-01-video-decoder-and-formats/acceptance.md → src/DrawEM.App/Application/Settings/ISettingsStore.cs
- `S5-02 input contract` --references--> `Unreadable`  [INFERRED]
  docs/v5/step-01-video-decoder-and-formats/acceptance.md → src/DrawEM.App/Application/Settings/ISettingsStore.cs

## Import Cycles
- None detected.

## Communities (171 total, 27 thin omitted)

### Community 0 - "SettingsEditorTests"
Cohesion: 0.13
Nodes (4): Evidence, SoundAction, Sound, SettingsEditorTests

### Community 1 - "StrokeRenderElement"
Cohesion: 0.18
Nodes (4): Stroke, PhysicalToLocalTransform, StrokeRenderElement, VisualChildrenCount

### Community 2 - "R4 release publishing roadmap"
Cohesion: 0.09
Nodes (21): ADR-0002: unsigned GitHub releases, conditional SignPath signing, Authenticode Signature, Microsoft Artifact Signing, Microsoft Store MSIX, OSI-Approved License Owner Decision, Owner questions (license, SignPath), SignPath Foundation Signing, Release publishing package (R4) (+13 more)

### Community 3 - "JsonSettingsStoreTests"
Cohesion: 0.10
Nodes (7): SettingsStoreException, JsonSettingsStoreTests, BackupPath, SettingsPath, NoReporter, RecordingReporter, Reasons

### Community 4 - "GlobalShortcutAdapterTests"
Cohesion: 0.09
Nodes (17): FakeCursorPositionSource, FakeEffectStartQueue, Dequeued, Enqueued, NextEpoch, Started, FakeKeyboardHookSource, FailingCursorPositionSource (+9 more)

### Community 5 - "Window"
Cohesion: 0.04
Nodes (60): BezierSmoothing, CanDecreaseMaxLength, CanDecreaseWidth, CanEditMaxLength, CanIncreaseMaxLength, CanIncreaseWidth, CanSave, CanSetNoLimit (+52 more)

### Community 6 - "v3 Step 6: Apply saved settings at runtime (task)"
Cohesion: 0.05
Nodes (55): v3 Step 1 acceptance criteria, Defaults: #FF4500, 4 px, Ctrl+Alt+Z, Ctrl+Alt+X, Settings Schema/Version Policy, v3 Settings Defaults, v3 Step 1 plan, Default fallback with retained damaged file, Durable replacement settings storage, Settings schema/version policy (+47 more)

### Community 7 - "Harness"
Cohesion: 0.07
Nodes (12): FakeNeutralKeyEmitter, Harness, Adapter, Effects, Gate, Log, NeutralKeys, Played (+4 more)

### Community 8 - "PlaySoundCommand"
Cohesion: 0.15
Nodes (8): ISoundFailureReporter, PlaySoundCommand, SampleFailureRouter, SoundSampler, IgnoringReporter, ThrowingReporter, RecordingReporter, SoundSamplerTests

### Community 9 - "system_windows"
Cohesion: 0.05
Nodes (12): DrawEM.Tests.Presentation.Settings, DrawEM.Tests.Presentation.Drawing, DrawEM.App.Presentation.Drawing, DrawEM.App.Presentation.Theme, DrawEM.App.Presentation.Tray, VideoPlaybackSpike, DrawEM.Tests.Presentation.Tray, ResourceDictionary (+4 more)

### Community 10 - "SettingsViewModel"
Cohesion: 0.05
Nodes (37): IShortcutCapture, SettingsCommand, Clear, Draw, Kind, Slot, SettingsCommandKind, Clear (+29 more)

### Community 11 - "DrawEM.App.Domain.Drawing"
Cohesion: 0.13
Nodes (9): DrawEM.App.Application.Drawing, DrawEM.App.Infrastructure.Drawing, DrawEM.Tests.Infrastructure.Drawing, DrawEM.App.Domain.Drawing, DrawEM.Tests.Application.Effects, DrawEM.Tests.Application.Drawing, DrawEM.Tests.Infrastructure.Effects, DrawEM.App.Infrastructure.Effects (+1 more)

### Community 12 - "Shortcut"
Cohesion: 0.11
Nodes (17): v5 / S5-02: implementation plan, SlotAction, Shortcut, Key, Modifiers, ShortcutError, IllegalKey, None (+9 more)

### Community 13 - "Theory"
Cohesion: 0.06
Nodes (13): EffectSurfaceLayout, DpiScale, LocalBounds, LocalSize, Monitor, LayerDependencyTests, AllowedLayerDependencies, NativeFunctionBridgeRule (+5 more)

### Community 14 - ".Window_BindsEveryFieldWithoutBindingErrors"
Cohesion: 0.09
Nodes (15): FakeCapture, Current, Ended, FakeEffectSampler, Forgets, Samples, Stops, FakeSampler (+7 more)

### Community 15 - "Fixture"
Cohesion: 0.12
Nodes (17): DrawEM.Tests.Application.Sound, FakePlayer, Calls, DisposeFailure, IsDisposed, Sound, StopFailure, FakeRequest (+9 more)

### Community 16 - "SoundChannelHost"
Cohesion: 0.13
Nodes (11): SoundChannelHost, StartHold, SoundChannelShutdownTimeoutException, SoundChannelHostTests, ThreadRecordingFactory, Created, OnCreate, OnPlay (+3 more)

### Community 17 - "R4-07 Tray Updates Plan"
Cohesion: 0.11
Nodes (19): %LOCALAPPDATA%\drawEM settings directory, Program.Main custom WPF entry, releases.win.json / full nupkg update feed, VelopackHookExitTests, Velopack, R4-07 Tray Updates Acceptance, R4-07 Tray Updates Plan, DRAWEM_UPDATE_FEED local feed (+11 more)

### Community 18 - "SlotViewModel"
Cohesion: 0.06
Nodes (32): EffectOption, All, SlotKind, Effect, Sound, SlotViewModel, Action, CanDecreaseMaxLength (+24 more)

### Community 19 - "ISoundPlayer"
Cohesion: 0.07
Nodes (17): ISoundPlayer, ISoundPlayerFactory, SoundPlaybackException, MediaSoundPlayer, MediaSoundPlayerFactory, FakePlayer, Calls, Sound (+9 more)

### Community 20 - "LoggingSoundFailureReporter"
Cohesion: 0.15
Nodes (5): BackgroundLogWriter, SettingsFailureDialog, SettingsSaveNotifications, LoggingSoundFailureReporter, LoggingSoundFailureReporterTests

### Community 21 - "DrawEM.App.Domain.Settings"
Cohesion: 0.13
Nodes (9): DrawEM.App.Domain.Settings, DrawEM.Tests.Application.Settings, DrawEM.App.Presentation.Settings, DrawEM.App.Domain.Effects, DrawEM.App.Domain.Sound, DrawEM.App.Infrastructure.Settings, DrawEM.App.Application.Settings, DrawEM.Tests.Infrastructure.Settings (+1 more)

### Community 22 - "ManagedSoundLibraryTests"
Cohesion: 0.18
Nodes (5): SoundImportException, ManagedSoundLibraryTests, LibraryDirectory, SourceDirectory, NoReporter

### Community 24 - "ITrayHost"
Cohesion: 0.22
Nodes (3): IApplicationLifetime, IOverlayLifetime, ITrayHost

### Community 25 - "Fixture"
Cohesion: 0.13
Nodes (8): EffectChannelControllerTests, Fixture, Controller, Failures, Log, OnShow, Playbacks, Time

### Community 26 - "List"
Cohesion: 0.25
Nodes (5): FakeMouseHookSource, Program, RunResult, Sample, ScenarioSeed

### Community 27 - "ScreenPoint"
Cohesion: 0.18
Nodes (8): DrawingSessionController, CompletedStrokes, ScreenPoint, OverlayWindowAdapter, DrawingSessionControllerTests, FakeOverlayView, LastRenderedState, OverlayWindowAdapterTests

### Community 28 - "DrawingModeInputGate"
Cohesion: 0.21
Nodes (9): DrawingModeInputGate, IsActive, IsBlockedUntilReleased, GlobalMouseInputAdapter, CountingMonitors, Queries, FakeMonitorBoundsSource, FakeMouseHookSource (+1 more)

### Community 29 - "Fixture"
Cohesion: 0.09
Nodes (13): EffectPlacement, Cursor, Monitor, EffectMonitorGuardTests, Fixture, Channel, Cursor, Displays (+5 more)

### Community 30 - "SettingsSnapshot"
Cohesion: 0.09
Nodes (21): ISoundLibrary, SoundCleanupFailure, SettingsSnapshot, ClearShortcut, Default, DefaultEffects, DrawShortcut, Slots (+13 more)

### Community 31 - "TrayApplication"
Cohesion: 0.16
Nodes (6): TrayApplication, FakeApplicationLifetime, FakeOverlay, FakeTrayHost, ThrowingDisposable, TrayApplicationTests

### Community 32 - "DrawEM.App.Application.Sound"
Cohesion: 0.10
Nodes (15): DrawEM.App.Infrastructure.Sound, DrawEM.Tests.Infrastructure.Sound, DrawEM.App.Application.Sound, SoundAssignment, SoundAssignments, Slots, SoundSlot, Slot1 (+7 more)

### Community 33 - "Fixture"
Cohesion: 0.10
Nodes (13): EffectSamplerTests, Fixture, Channel, Cursor, Failures, Guard, Log, Monitors (+5 more)

### Community 34 - "SoundChannelController"
Cohesion: 0.12
Nodes (14): AlwaysCurrent, IsCurrent, Attempt, Command, Deadline, OnCompleted, OnFailed, Player (+6 more)

### Community 35 - "SoundReference"
Cohesion: 0.10
Nodes (19): ActiveSettings, Current, SoundReference, DisplayName, LibraryFileName, ActiveSettingsTests, IdleShortcuts, NoSettingsFailures (+11 more)

### Community 36 - "Harness"
Cohesion: 0.10
Nodes (13): BuiltInEffect, EffectCatalog, BuiltIn, EffectShortcutTests, Harness, Adapter, Cursor, Effects (+5 more)

### Community 37 - "SettingsEditor"
Cohesion: 0.08
Nodes (9): IEffectSampler, ISoundSampler, SettingsEditor, ClearShortcut, Color, DrawShortcut, Slots, Smoothing (+1 more)

### Community 38 - "Rig"
Cohesion: 0.08
Nodes (25): BlockingPlayerFactory, Blocked, BlockedPath, BlockInPlay, Events, NewPlayStarted, OldPlayStarted, Release (+17 more)

### Community 39 - "EffectId"
Cohesion: 0.10
Nodes (10): DrawEM.Tests.Domain.Effects, EffectId, Value, BuiltInEffectAnimations, LottieFrameRenderer, EffectCatalogTests, BuiltInEffectAnimationsTests, BuiltInIds (+2 more)

### Community 40 - "Lottie Simple License"
Cohesion: 0.16
Nodes (24): Built-in Lottie Effect, Design Barn Inc., Lottie Simple License (FL 9.13.21), Lottie Simple License, LottieFiles (Design Barn Inc.), big-bada-boom.json (Lottie effect), Built-in Effect Sources, celebration-confetti.json (Lottie effect) (+16 more)

### Community 41 - ".Evaluate"
Cohesion: 0.17
Nodes (8): DrawEM.Tests.Application.Video, AvcConfiguration, ConstraintSet1, Mp4AudioTrack, Mp4MediaInfo, Mp4VideoTrack, VideoSupportPolicy, VideoSupportPolicyTests

### Community 42 - "GlobalShortcutAdapter"
Cohesion: 0.11
Nodes (6): Cancelled, Captured, ShortcutCaptureResult, GlobalShortcutAdapter, IsCapturing, INeutralKeyEmitter

### Community 43 - "ShortcutKey"
Cohesion: 0.11
Nodes (12): ShortcutKey, Kind, Value, EffectBinding, KeyChord, ShortcutBindings, Clear, Draw (+4 more)

### Community 44 - "DrawEM.App.Infrastructure"
Cohesion: 0.11
Nodes (7): DrawEM.App.Infrastructure, DrawEM.Tests.Infrastructure, DrawEM.Tests, VirtualKeys, AppIconTests, StaThread, WpfCollection

### Community 45 - "Harness"
Cohesion: 0.12
Nodes (13): Harness, Controller, Displays, EffectChannel, Effects, Players, Sessions, Sound (+5 more)

### Community 46 - "v3 Step 8: Publish and verify on Windows (task)"
Cohesion: 0.12
Nodes (24): Stage 1 Manual Desktop Gate, Right Alt reserved for AltGr, v3 Step 3 acceptance criteria, v3 Step 3 plan, GlobalShortcutAdapter, Right Alt detection by actual key state (not LLKHF_INJECTED), SoundChannelHost, v3 Step 3: Configurable action shortcuts (task) (+16 more)

### Community 47 - "MediaVideoPlayer"
Cohesion: 0.10
Nodes (10): VideoOpened, VideoPlaybackException, VideoPlaybackFailure, MediaVideoPlayer, Video infrastructure, Run, Completed, Failure (+2 more)

### Community 48 - "drawEM architecture"
Cohesion: 0.08
Nodes (42): SkiaSharp allowed only in Presentation, Action slot, ActiveSettings, ApplicationExitPolicy, drawEM architecture, BackgroundLogWriter<T>, Per-monitor channels and global sound channel, App.xaml.cs composition root (+34 more)

### Community 49 - "S4-11 Stop Effects Through App Lifecycle (acceptance)"
Cohesion: 0.17
Nodes (20): Freehand Drawn Stroke Motif, drawEM Prototype Tray Icon, v3 Step 7 Settings Window, EffectMonitorGuard, S4-11 Stop Effects Through App Lifecycle (acceptance), S4-11 Acceptance criteria, EffectFailureLog, EffectMonitorGuard.StopEffects() (+12 more)

### Community 50 - "RuntimeSettingsTests"
Cohesion: 0.13
Nodes (10): FakePlayer, Calls, Path, NoFailures, NoSettingsFailures, PlayerFactory, Created, RuntimeSettingsTests (+2 more)

### Community 51 - "EffectSurfaceWindow"
Cohesion: 0.12
Nodes (9): EffectPlaybackException, EffectSurfaceWindow, Layout, LottieEffectSurface, LottiePlayback, PlaybackState, CannotLoop, Completed (+1 more)

### Community 52 - "SaveHarness"
Cohesion: 0.10
Nodes (23): FakeStore, Failure, OnSave, Saved, SaveHarness, Channel, Controller, EffectChannel (+15 more)

### Community 53 - "ActionSlot"
Cohesion: 0.10
Nodes (10): ActionSlot, Action, IsEmpty, Number, EffectAction, Effect, MaxLength, SettingsError (+2 more)

### Community 54 - ".Save"
Cohesion: 0.07
Nodes (16): IActiveShortcuts, Invalid, ISaveSoundChannel, ISettingsSave, ISettingsSaveNotifications, ISoundStartHold, NotSaved, Saved (+8 more)

### Community 55 - "Step 2 Implementation Review"
Cohesion: 0.26
Nodes (13): sound.log failure log (%LOCALAPPDATA%\drawEM\logs), SoundFailure record, SoundFailureLog, Step 2 Implementation Review, ISoundFailureReporter, ISoundPlayer (playback port), ISoundPlayerFactory, LoggingSoundFailureReporter (+5 more)

### Community 57 - ".OnStartup"
Cohesion: 0.14
Nodes (6): AppFailureLog, DefaultPath, ApplicationExitPolicy, StartupFailure, AppFailureLogTests, StartupFailureTests

### Community 58 - "JsonSettingsStore"
Cohesion: 0.32
Nodes (3): JsonSettingsStore, DefaultDirectory, SettingsPath

### Community 59 - "DrawEM.App.Presentation.Effects"
Cohesion: 0.22
Nodes (3): DrawEM.App.Presentation.Effects, DrawEM.Tests.Presentation.Effects, LottiePlaybackTests

### Community 60 - "EffectChannelController"
Cohesion: 0.12
Nodes (11): EffectChannelController, ActiveInstance, Run, Deadline, Instance, OnCompleted, OnFailed, Playback (+3 more)

### Community 61 - "ReleaseScriptsTests"
Cohesion: 0.16
Nodes (3): ReleaseScriptsTests, ScriptResult, Output

### Community 62 - "Mp4VideoValidator"
Cohesion: 0.13
Nodes (13): Automated tests, Environment and playback path, Evidence, Fixtures and generator, Forced playback-open failure, Limitations, Supported profile, v5 / S5-01: acceptance criteria (+5 more)

### Community 63 - "IntPtr"
Cohesion: 0.13
Nodes (10): Win32MouseHookSource, Events, INPUT, InputUnion, KBDLLHOOKSTRUCT, KEYBDINPUT, MOUSEINPUT, NativeMethods (+2 more)

### Community 64 - "S4-07 acceptance: stop effects when switching monitors"
Cohesion: 0.20
Nodes (18): S4-07 acceptance: stop effects when switching monitors, S4-07 Acceptance Criteria, EffectMonitorGuard.CheckCursor frame check, EffectMonitorGuard, EffectMonitorGuardTests, EffectSurfaceWindow, GlobalShortcutAdapter, IDisplayChangeSource (+10 more)

### Community 65 - "MonitorBounds"
Cohesion: 0.14
Nodes (8): MonitorBounds, CursorSurfaceBounds, EffectCanvasPlacement, EffectRenderLayout, CountingMonitorBoundsSource, Queries, EffectCanvasPlacementTests, EffectRenderLayoutTests

### Community 67 - "Fixture"
Cohesion: 0.10
Nodes (16): FakeFailureReporter, FakeUpdateService, ApplyFailure, CheckCount, CheckFailure, IsInstalled, LastToken, PendingVersion (+8 more)

### Community 68 - "R4-02 implementation plan"
Cohesion: 0.15
Nodes (15): SHA256SUMS.txt and GitHub build-provenance attestations (actions/attest@v4), One-Byte Mutation Check, R4-02 acceptance criteria, actions/attest@v4 Build Provenance, gh attestation verify, R4-02 implementation plan, SHA256SUMS.txt Manifest, SHA256SUMS.txt manifest format (sha256sum -c) (+7 more)

### Community 70 - "release-publishing/STEPS.md"
Cohesion: 0.15
Nodes (29): ADR-0002 Release Signing and License, drawEM v4 Parallel Work Packages, v3 Step 8 Windows Acceptance Gate, Visual Effects Package (S4), Release Publishing README, ADR-0002 Release Signing License, R4 Release Publishing Roadmap, v4 Release Publishing Roadmap (+21 more)

### Community 71 - "drawEM v4 Roadmap: Built-in Monitor and Cursor Effects"
Cohesion: 0.09
Nodes (40): ADR 0001 Lottie Built-in Effects, Built-in Lottie Effect, Built-in effect catalog (Domain/Effects), Confetti (Monitor effect), drawEM v4 Roadmap: Built-in Monitor and Cursor Effects, EffectChannelController, EffectSurfaceWindow (nonactivating click-through), EffectAction (+32 more)

### Community 72 - "drawEM v3 Roadmap: Drawing and Action Settings"
Cohesion: 0.11
Nodes (19): Step 1 Implementation Review, PlaySoundCommand, SoundAssignments (code-owned Slots), SoundAssignments.Slots, SoundConfiguration (Resolve / PathOf), SoundId, SoundSlot, Eight Sound Slots Ctrl+Alt+1..8 (+11 more)

### Community 73 - ".RunFixtureAsync"
Cohesion: 0.11
Nodes (6): Goertzel, AudioLevel, Program, ToneProbe, ScreenSample, LitFraction

### Community 74 - "LayerDependencyTests.cs"
Cohesion: 0.15
Nodes (4): DrawEM.Tests.Release, DrawEM.Tests.Architecture, RetiredSoundAssignmentsTests, VelopackHookExitTests

### Community 75 - "Settings Storage README"
Cohesion: 0.19
Nodes (17): Numbered Schema 1 Migration Backup, S4-05 Acceptance: Save and Load Effect Assignments, EffectCatalog, JsonSettingsStore, ManagedSoundLibrary, SettingsJson, S4-05 Implementation Plan, S4-05 task: save and load effect assignments (+9 more)

### Community 76 - "Portable win-x64 ZIP"
Cohesion: 0.11
Nodes (9): Portable win-x64 ZIP, release.yml Release Workflow, WinGet Portable ZIP Listing, Evidence, Implementation, R4-01: acceptance criteria, ReleaseScriptsTests, Validation (+1 more)

### Community 78 - "ManagedSoundLibrary"
Cohesion: 0.19
Nodes (3): ManagedSoundLibrary, DefaultDirectory, LibraryDirectory

### Community 79 - "drawEM v4: out of scope"
Cohesion: 0.15
Nodes (9): Dependabot config (nuget, github-actions, FIX prefix), Dependabot config, PR lint workflow, PR lint workflow (branch name and title check), Branch and PR title work-id check, drawEM rules (AGENTS.md), drawEM agent rules, drawEM v4: out of scope (+1 more)

### Community 80 - "IDisposable"
Cohesion: 0.22
Nodes (5): CompositeDisposable, CompositeDisposableTests, FakeDisposable, FakeDisposable, TimedOutSound

### Community 81 - "Action"
Cohesion: 0.14
Nodes (6): StartEffectCommand, EffectSampleFailureRouter, EffectSampler, IEffectStartQueue, EffectSample, Effect

### Community 82 - "FEAT-005: Assisted E2E Runner"
Cohesion: 0.15
Nodes (21): drawEM v1 roadmap: drawing, Step 7 acceptance results (conditional pass), drawEM manual smoke test, Step 6 tray lifecycle and packaging plan, Lifecycle seams (ITrayHost, IOverlayLifetime, IApplicationLifetime), Step 7 acceptance pass plan, Stage 1 Acceptance Results: Sound Command, App.xaml.cs composition root (+13 more)

### Community 83 - "DrawEM.Tests.csproj"
Cohesion: 0.09
Nodes (16): coverlet.collector (10.1.0), Microsoft.NET.Test.Sdk (18.10.1), NAudio.Wasapi (2.2.1), NetArchTest.Rules (1.3.2), SkiaSharp.Skottie (4.153.1), Velopack (1.2.161), xunit (2.9.3), xunit.runner.visualstudio (4.0.0) (+8 more)

### Community 84 - "Mp4Probe"
Cohesion: 0.26
Nodes (7): Rejection diagnostics and timing, S5-02 input contract, BoxReader, Mp4FormatException, Failure, Mp4Probe, S5-01 video fixtures

### Community 85 - "NotifyIconTrayHost"
Cohesion: 0.12
Nodes (9): v4 / FEAT-011: implementation plan, ITrayMenu, NotifyIconTrayHost, IconUri, TrayMenuPlacement, FakeTrayMenu, Shown, Updates (+1 more)

### Community 86 - "system_io"
Cohesion: 0.13
Nodes (4): DrawEM.App.Infrastructure.Video, RenderLagHarness, DrawEM.Tests.Infrastructure.Video, DrawEM.App.Application.Video

### Community 87 - "UpdateController"
Cohesion: 0.05
Nodes (20): DrawEM.Tests.Application.Updates, DrawEM.Tests.Infrastructure.Updates, DrawEM.App.Infrastructure.Updates, DrawEM.App.Application.Updates, DrawEM.App, IUpdateFailureReporter, IUpdateService, IsInstalled (+12 more)

### Community 88 - "Sound Infrastructure README"
Cohesion: 0.24
Nodes (19): Sound application README, ActiveSettings, ISoundFailureReporter, ISoundPlayer, ISoundPlayerFactory / ISoundPlayer, PlaySoundCommand, Sound Application README, SoundChannelController (+11 more)

### Community 89 - "Stage 1 sound implementation plan"
Cohesion: 0.13
Nodes (36): drawEM v2 Roadmap: Screen Actions, Ctrl+Alt+Z Draw / Ctrl+Alt+X Clear Shortcuts, v2 roadmap: screen actions, Global sound channel, Ctrl+Alt+1..8 Sound Shortcut Slots, Ten-second playback cap, Confirmed test boundaries, Sound Command Business Test Scenarios (+28 more)

### Community 90 - "FIX-006: Single Screen Edge"
Cohesion: 0.21
Nodes (13): GlobalShortcutAdapter, IKeyboardHookSource, VirtualKeys, First Key-Down Trigger (no auto-repeat), FIX-006: Single Screen Edge, DrawingModeInputGate (StopAtBoundary), DrawingSessionController, GlobalMouseInputAdapter (OnPointerMoved) (+5 more)

### Community 91 - "Win32SessionInterruptionSource"
Cohesion: 0.14
Nodes (3): EffectStopRoutes, ISessionInterruptionSource, Win32SessionInterruptionSource

### Community 92 - "UiThemeState"
Cohesion: 0.24
Nodes (3): UiThemeState, Current, TrayMenuWindowTests

### Community 93 - "drawEM smoke test"
Cohesion: 0.09
Nodes (23): build-test-publish job, CI workflow (build, test, coverage, publish, Velopack smoke), CI workflow, .NET SDK pinned by global.json, Velopack packaging smoke step, Warnings as errors build, Release workflow, Tag-triggered GitHub Release (drawEM-<version>-win-x64.zip) (+15 more)

### Community 94 - "S4-09 Preview Draft Effects (acceptance)"
Cohesion: 0.10
Nodes (29): IEffectSurface Presentation Port, S4-09 Preview Draft Effects (acceptance), S4-09 Acceptance criteria, EffectChannelController, EffectSampleFailureRouter, EffectSampler, IEffectSampler port, Sample draft effect preview (+21 more)

### Community 95 - "ResourceDictionary"
Cohesion: 0.13
Nodes (18): IsDropDownOpen, Body, Box, Mark, Moon, PART_ContentHost, PART_Popup, PART_SelectedContentHost (+10 more)

### Community 96 - "TrayMenuWindow"
Cohesion: 0.15
Nodes (12): Body, ExitItem, SettingsItem, SettingsText, StopEffectsItem, UpdateItem, UpdateText, Window (+4 more)

### Community 97 - "GlobalShortcutAdapter"
Cohesion: 0.10
Nodes (25): S4-01 Implementation Plan, Nonactivating Input-Transparent Effect Window, Renderer Decision, S4-01: Prove the Effect Window, S4-02 Acceptance Criteria, EffectChannelController, Effect Invocation (instance ID, generation, placement), S4-02 Implementation Plan (+17 more)

### Community 98 - "S4-08 acceptance: choose effects in Settings"
Cohesion: 0.20
Nodes (15): S4-08 Acceptance Criteria, CollectionViewSource effect grouping, EffectOption.All (grouped by placement), Placement groups (Monitor: Confetti, Cursor: Focus ring), S4-08 acceptance: choose effects in Settings, SettingsEditorTests / SettingsViewModelTests / SettingsWindowTests, SettingsEditor (SelectEffect, ClearSlot), SettingsEditor.SelectEffect / ClearSlot (+7 more)

### Community 99 - "ManualTimeProvider"
Cohesion: 0.16
Nodes (5): ManualTimeProvider, ActiveTimerCount, TimestampFrequency, ManualTimer, DueAt

### Community 100 - ".Attach"
Cohesion: 0.16
Nodes (7): GlassBackdrop, Supported, NativeMethods, POINT, UiTheme, Dark, Light

### Community 101 - "FEAT-009-effect-loop-and-limit/task.md"
Cohesion: 0.17
Nodes (11): v4 / FEAT-009: acceptance criteria, EffectAction (Loop, MaxLength), EffectChannelController, LottiePlayback, v4 / FEAT-009: implementation plan, Documentation, Playback, Previous behavior (+3 more)

### Community 102 - "Lottie built-in effects via SkiaSharp.Skottie"
Cohesion: 0.29
Nodes (8): Built-in effect, Effect, CONTEXT.md domain glossary, drawEM domain glossary, Imported effect, Placement (Monitor / Cursor), ADR 0001: Lottie built-in effects, SkiaSharp.Skottie Lottie player

### Community 103 - "R4-06 Velopack Installer Plan"
Cohesion: 0.14
Nodes (14): GitHub release Environment, SIGNPATH_API_TOKEN, SIGNPATH_API_TOKEN in protected release Environment, SignPath Foundation, SignPath Foundation Code Signing, InstallerSha256, WinGet manifest (zip + nested portable), Portable ZIP drawEM-<version>-win-x64.zip (+6 more)

### Community 104 - "drawEM README"
Cohesion: 0.09
Nodes (27): Build provenance attestation, Create draft release step (gh release create --draft --verify-tag), Package step, Release workflow (release.yml), SHA256SUMS.txt download manifest, Verify tag step, R4-04 signing step (blocked), ADR-0002: Releases may start unsigned; signing depends on license and SignPath (+19 more)

### Community 105 - "Steps"
Cohesion: 0.20
Nodes (10): First action, R4-01: create a versioned draft release, R4-02: publish checksums and provenance, R4-03: pass first-release acceptance, R4-04: add conditional SignPath signing, R4-05: list stable releases in WinGet, R4-06: package a per-user installer, R4-07: add consent-based tray updates (+2 more)

### Community 106 - "ICursorPositionSource"
Cohesion: 0.18
Nodes (7): ICursorPositionSource, Win32CursorPositionSource, SettableCursor, Available, Position, Reads, RecoveringCursorPositionSource

### Community 107 - "VideoValidationResult"
Cohesion: 0.11
Nodes (16): IVideoValidator, Video application, SupportedVideo, VideoValidationFailure, Corrupt, NotMp4, NoVideoTrack, Unreadable (+8 more)

### Community 108 - "FEAT-011-glass-ui/plan.md"
Cohesion: 0.23
Nodes (9): v4 / FEAT-011: acceptance criteria, GlassDark/GlassLight/GlassStyles XAML Dictionaries, GlassBackdrop (Acrylic, build 22621+), TrayMenuPlacement, TrayMenuWindow / ITrayMenu, UiThemeState, Previous behavior, Required behavior (+1 more)

### Community 110 - "SettingsErrorCode"
Cohesion: 0.33
Nodes (6): SettingsErrorCode, DuplicateShortcut, InvalidWidth, MissingShortcut, SlotLayout, UnknownEffect

### Community 111 - "DrawingStyle"
Cohesion: 0.22
Nodes (6): v4 / FEAT-012: implementation plan, DrawingStyle, HexColor, StrokeWidth, Pixels, DeviceSurface

### Community 113 - ".Run"
Cohesion: 0.27
Nodes (3): DrawingState, StrokeRenderElementTests, WidthsAndScales

### Community 114 - "OverlayWindow"
Cohesion: 0.18
Nodes (4): IOverlayView, Window, OverlayWindow, OverlayWindowRenderTests

### Community 115 - "StrokeSmoothing"
Cohesion: 0.14
Nodes (14): Evidence, v4 / FEAT-012: acceptance criteria, Out of scope, Per stroke, Previous behavior, Required behavior, Settings file, Settings window (+6 more)

### Community 116 - "S4-03 Acceptance Criteria"
Cohesion: 0.12
Nodes (26): IEffectSurface / IEffectPlayback Port, S4-03 acceptance: play built-in Lottie effects, S4-03 Acceptance Criteria, BuiltInEffectAnimations, Confetti Effect (Monitor), EffectFailureLog / LoggingEffectFailureReporter, EffectRenderLayout, Flashing Check (max three flashes per second) (+18 more)

### Community 117 - "SoundId"
Cohesion: 0.22
Nodes (6): SoundId, Value, SoundFailure, SoundFailureLog, DefaultPath, SoundFailureLogTests

### Community 119 - ".CreatePieces"
Cohesion: 0.26
Nodes (6): DrawEM.Tests.Domain, Line, Quadratic, StrokePathPiece, StrokeSmoothingGeometry, StrokeSmoothingGeometryTests

### Community 121 - "KeyboardHookEvents"
Cohesion: 0.23
Nodes (6): IKeyboardHookSource, KeyDirection, Down, Up, KeyboardHookEvents, KeyboardHookEventsTests

### Community 122 - "RenderLagHarness tool"
Cohesion: 0.36
Nodes (10): F03 harness raw output (after fix), F03 harness raw output (after fix), F03 harness raw output (before fix), F03 harness raw output (before fix), DrawingState.Generation reset signal, F03 harness results, F03 synthetic harness results (before/after), RenderLagHarness tool (+2 more)

### Community 123 - "Func"
Cohesion: 0.21
Nodes (5): IMouseHookSource, MouseHookEvents, MouseHookEventsTests, ButtonMessages, WheelMessages

### Community 125 - "FakePicker"
Cohesion: 0.33
Nodes (5): ISoundFilePicker, FakePicker, Next, Picking, Picks

### Community 126 - "CLAUDE.md graphify rules"
Cohesion: 0.67
Nodes (3): CLAUDE.md graphify rules, graphify, graphify knowledge graph (graphify-out)

### Community 127 - "TrayMenuCommand"
Cohesion: 0.33
Nodes (5): TrayMenuCommand, Exit, Settings, StopEffects, Update

### Community 128 - "NativeFunctionBridgeRuleTests"
Cohesion: 0.15
Nodes (7): AsyncProbe, ClosureProbe, DelegateToPointerProbe, IteratorProbe, ManagedCollectionProbe, NativeFunctionBridgeRuleTests, PointerToDelegateProbe

### Community 132 - "SoundReference"
Cohesion: 0.67
Nodes (3): Sound domain README, Sound Domain README, SoundReference

### Community 134 - "S4-12 Acceptance: Publish and Verify on Windows"
Cohesion: 0.27
Nodes (11): S4-12 Publish and Verify on Windows (acceptance), Automated Gate (701 tests, win-x64 publish), Published Build Identity (SHA-256), S4-12 Acceptance: Publish and Verify on Windows, S4-12 Published-App Checks, v4 Release Blockers, S4-12 plan: publish and verify on Windows, 100-invocation shortcut-to-present latency (+3 more)

### Community 135 - "LoggingEffectFailureReporter"
Cohesion: 0.22
Nodes (6): EffectFailure, EffectFailureLog, DefaultPath, LoggingEffectFailureReporter, TextFileLogSink, EffectFailureLogTests

### Community 136 - "LoggingUpdateFailureReporter"
Cohesion: 0.28
Nodes (5): LoggingUpdateFailureReporter, UpdateFailure, UpdateFailureLog, DefaultPath, UpdateFailureLogTests

### Community 139 - ".Load"
Cohesion: 0.14
Nodes (13): ISettingsStore, Loaded, Missing, SettingsLoadResult, Unreadable, ISettingsFailureReporter, SettingsStartup, StartupSettings (+5 more)

### Community 140 - "WidthBox"
Cohesion: 0.20
Nodes (5): HexText, WidthText, HexBox, WidthBox, TextBox

### Community 141 - "Product contract"
Cohesion: 0.20
Nodes (10): Action slots and media, Audio and preview, Completion, Delivery order, drawEM v5 roadmap: fullscreen MP4 video, Outcome, Playback and stop behavior, Playback surface and input (+2 more)

### Community 142 - "DllImport"
Cohesion: 0.11
Nodes (8): MONITORINFO, MSLLHOOKSTRUCT, NativeMethods, POINT, RECT, NativeMethods, POINT, RECT

### Community 143 - "step-04-video-controls-and-lifecycle/task.md"
Cohesion: 0.22
Nodes (7): Evidence, v5 / S5-04: acceptance criteria, v5 / S5-04: implementation plan, Out of scope, Required behavior, Task, v5 / S5-04: connect controls and lifecycle

### Community 144 - "App"
Cohesion: 0.08
Nodes (7): Application, App, InstanceActivation, DefaultName, SingleInstanceGuard, DefaultName, WpfApplicationLifetime

### Community 145 - "GlassBackdropTests.cs"
Cohesion: 0.40
Nodes (3): DrawEM.Tests.Presentation.Theme, GlassBackdropTests, UiThemeStateTests

### Community 146 - "SamplingEditor"
Cohesion: 0.40
Nodes (4): SamplingEditor, Failures, RunningStates, Sampler

### Community 147 - "step-05-video-publish/task.md"
Cohesion: 0.22
Nodes (7): Evidence, v5 / S5-05: acceptance criteria, v5 / S5-05: implementation plan, Out of scope, Required outcome, Task, v5 / S5-05: verify the published application

### Community 149 - "EffectSurfaceHost"
Cohesion: 0.25
Nodes (3): EffectSurfaceHost, Visual, VisualChildrenCount

### Community 150 - "FakePlayback"
Cohesion: 0.25
Nodes (6): FakePlayback, CompletedHandler, DisposeCount, DisposeFailure, FailedHandler, Instance

### Community 152 - "RecordingEffectSurface"
Cohesion: 0.08
Nodes (21): IEffectPlayback, IEffectSurface, Playback, RecordingSurface, Disposed, Last, Shown, FailingSurface (+13 more)

### Community 154 - "ErrorsText"
Cohesion: 0.40
Nodes (5): Errors, Status, ErrorsText, StatusText, TextBlock

### Community 155 - "step-03-fullscreen-video-playback/acceptance.md"
Cohesion: 0.40
Nodes (3): Evidence, v5 / S5-03: acceptance criteria, v5 / S5-03: implementation plan

### Community 156 - "%LOCALAPPDATA%\drawEM settings directory"
Cohesion: 0.67
Nodes (3): %LOCALAPPDATA%\drawEM settings directory, JsonSettingsStore.DefaultDirectory, VelopackPackageIdentityTests

### Community 157 - "drawEM v5: fullscreen video"
Cohesion: 0.50
Nodes (4): drawEM v5: fullscreen video, Package structure, Steps, Terms

### Community 161 - "v5 / S5-01: prove MP4 playback and choose supported profiles"
Cohesion: 0.50
Nodes (4): Out of scope, Required outcome, Task, v5 / S5-01: prove MP4 playback and choose supported profiles

### Community 163 - "v5 / S5-02: add video actions and managed imports"
Cohesion: 0.50
Nodes (4): Out of scope, Required behavior, Task, v5 / S5-02: add video actions and managed imports

### Community 164 - "v5 / S5-03: play video fullscreen on the active monitor"
Cohesion: 0.50
Nodes (4): Out of scope, Required behavior, Task, v5 / S5-03: play video fullscreen on the active monitor

### Community 165 - "ShortcutCaptureRejection"
Cohesion: 0.50
Nodes (4): Rejected, ShortcutCaptureRejection, RightAlt, TooFewModifiers

### Community 166 - "ShortcutKeyKind"
Cohesion: 0.50
Nodes (4): ShortcutKeyKind, Digit, Function, Letter

## Knowledge Gaps
- **583 isolated node(s):** `python`, `CompletedStrokes`, `ActiveInstance`, `Instance`, `Playback` (+578 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 885 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `drawEM v4 Roadmap: Built-in Monitor and Cursor Effects` connect `drawEM v4 Roadmap: Built-in Monitor and Cursor Effects` to `S4-07 acceptance: stop effects when switching monitors`, `S4-08 acceptance: choose effects in Settings`, `FEAT-009-effect-loop-and-limit/task.md`, `release-publishing/STEPS.md`, `Lottie built-in effects via SkiaSharp.Skottie`, `drawEM v3 Roadmap: Drawing and Action Settings`, `Lottie Simple License`, `drawEM README`, `Settings Storage README`, `S4-12 Acceptance: Publish and Verify on Windows`, `v3 Step 8: Publish and verify on Windows (task)`, `drawEM v4: out of scope`, `drawEM architecture`, `S4-11 Stop Effects Through App Lifecycle (acceptance)`, `S4-03 Acceptance Criteria`, `Stage 1 sound implementation plan`, `S4-09 Preview Draft Effects (acceptance)`?**
  _High betweenness centrality (0.141) - this node is a cross-community bridge._
- **Are the 93 inferred relationships involving `ScreenPoint` (e.g. with `.Move()` and `.PushMonitorClip()`) actually correct?**
  _`ScreenPoint` has 93 INFERRED edges - model-reasoned connections that need verification._
- **What connects `python`, `CompletedStrokes`, `ActiveInstance` to the rest of the system?**
  _583 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `SettingsEditorTests` be split into smaller, more focused modules?**
  _Cohesion score 0.12862745098039216 - nodes in this community are weakly interconnected._
- **Why does `v3 Step 8: Publish and verify on Windows (task)` connect `v3 Step 8: Publish and verify on Windows (task)` to `drawEM v3 Roadmap: Drawing and Action Settings`, `release-publishing/STEPS.md`, `v3 Step 6: Apply saved settings at runtime (task)`, `drawEM v4 Roadmap: Built-in Monitor and Cursor Effects`?**
  _High betweenness centrality (0.084) - this node is a cross-community bridge._
- **Should `R4 release publishing roadmap` be split into smaller, more focused modules?**
  _Cohesion score 0.08615384615384615 - nodes in this community are weakly interconnected._
- **Why does `v4 / FEAT-009: implementation plan` connect `FEAT-009-effect-loop-and-limit/task.md` to `Action`, `EffectSurfaceWindow`, `ActionSlot`?**
  _High betweenness centrality (0.074) - this node is a cross-community bridge._