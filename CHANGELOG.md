# Changelog
All notable changes to this package will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-02-28

### This is the first release of *\<PsigenVision Player Loop Timers\>*.

### Added
- **CountdownTimer**: A basic countdown timer implementation that decrements over time.
- **TimerManager**: Centralized timer management, allowing registration, deregistration, and updating of timers.
- **TimerBootStrapper**: Integration of `TimerManager` into Unity's `Update` Player Loop for automatic timer updates.
- **PlayerLoopUtils**: Helper utilities located in a separate PsigenVision Utilities package for modifying and debugging Unity's Player Loop structure.
- Basic structure for creating custom timers by extending the `Timer` abstract class.

### Notes
- This package is inspired by and based on `git-amend`'s Improved Timers package and follows their tutorial.
- The project is in its **first release** and may not function perfectly.
- **Known Issue**:
    - The `TimerBootStrapper.Initialize` method currently faces an issue where the extracted current player loop (`PlayerLoop.GetCurrentPlayerLoop()`) is returning `null`. This requires debugging.
- The package is not yet fully functional and is a **work in progress**.

---

## [0.1.1] - 2026-02-28

### This is a fix patch for some logging that threw errors

### Fixed
- Removed issue with logging issue in the TimerBootstrapper in which the type of the cached currentPlayerLoop was being requested, which is always null

---
## [0.1.2] - 2026-03-02

### This is a small refactoring and addition of callback events.

### Added
- **OnTimerPause** and **OnTimerResume** callbacks added to Timer and all its inheritors, called by **Pause** and **Resume** methods, respectively
- **Start** and **Stop** methods now track timer start-state using flag
- **Pause** and **Resume** guarded by start-state flag (not executed if timer is not started)
- All callbacks initially assigned to null rather than an anonymous delegate for performance purposes
- All methods made virtual for maximum extensibility

---
## [0.1.3] - 2026-03-02

### A small refactoring and addition of callback events.

### Added
- **OnTimerFinish** callback added to Timer and all its inheritors, called within a newly added Stop method that accepts the boolean finished parameter
- Added **protected void Stop(bool finished)** method to perform all timer-stopping logic, and invoke the appropriate callback based on the finished parameter (OnTimerFinish for finished = true, OnTimerStop otherwise)

### Changed
- Adjust public **Stop()** method to simply call **Stop(false)**, retaining its original logic and callback invocation
- In the CountdownTimer class, call Stop(true) rather than Stop() within Update() method to ensure invocation of the OnTimerFinish callback
- Convert all delegate Action callbacks in the Timer class to Action events for safety
- Remove/Comment out any logging/printing methods left over from development stage

---
## [0.1.4] - 2026-03-02

### A small refactoring chore - renamed namespace from "ImprovedTimers" to "PlayerLoopTimers"

---
## [0.1.5] - 2026-03-13

### A small refactoring and dependency update

### Refactored
- Moved failure logging from PlayerLoopUtils.HandleSubSystemLoop to TimerBootStrapper.InsertTimeManager

### Updated Dependencies
- Updated PsigenVision.Utilities package dependency to v1.0.20

---
## [0.1.6] - 2026-04-09

### New Dependency

### Updated Dependencies
- Included the com.psigenvision.utilities.native package as a dependency, as it contains the PlayerLoopUtils upon which this package depends.
> _Note from Developer_: I did not remove the .txt version of that script in case individuals are only interested in the code on which this package depends. The inclusion of this dependency is largely for my own architecture.

---

## [0.1.8] - 2026-08-28

### **Documentation Change After Extraction of Core Utilities package from Native Utilities package**
- Documented that, when installing a version of native utilities at or above 0.9.11, the package ["com.psigenvision.utilities.core"](https://github.com/kokogamedev/Unity-Core-Scripting-Utilities.git) must also be installed due to native utilities now having core utilities as a dependency.

----

## [0.1.9] - 2026-12-08

### Fixed
- Build failure caused by PlayModeStateChange being referenced in runtime code.
- TimerBootStrapper now correctly isolates Editor-only playmode cleanup logic.

### Notes
PlayModeStateChange and EditorApplication.playModeStateChanged are Editor-only APIs.
Cleanup of injected player loop systems is only required inside the Unity Editor.

---