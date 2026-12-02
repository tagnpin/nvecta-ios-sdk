# CHANGE LOG

## Version 1.0.9 _(December 02, 2026)_

### Updated

- System events optimised.
- Minor bug fixes.
- Code optimisation and performance enhancement.

## Version 1.0.8 _(December 02, 2026)_

### Updated

- System event optimised for `utm_visit` event on fist Install.
- Minor bug fixes.
- Code optimisation and performance enhancement.

## Version 1.0.7 _(November 27, 2026)_

### Updated

- Optimised `PrivacyInfo` info of `NVECTAAdTrackingSDK`
- Updated minimum deployment taget set to iOS 14 for `NVECTAAdTrackingSDK`
- Bug fixes
- Code optimisation and performance enhancement

## Version 1.0.6 _(November 26, 2026)_

### Updated

- Optimised `PrivacyInfo` info into `NVECTAAdTrackingSDK`
- Bug fixes
- Code optimisation and performance enhancement

## Version 1.0.5 _(November 14, 2026)_

### Updated

- Optimised Sticky Banner close button UI
- bug fixes
- Internal Code Optimisation and performance enhancement

## Version 1.0.4 _(November 06, 2026)_

### Updated

- Updated minimum deployment taget set to iOS 14 for `NVECTAAdTrackingSDK`
- bug fixes
- code optimisation and performance enhancement

## Version 1.0.3 _(October 29, 2026)_

### Updated

- Simplify integration steps by using register with configration function
- system events updated
- bug fixes
- code optimisation and performance enhancement

## Version 1.0.2 _(October 06, 2026)_

Adding `.podspec` file to add cocoapod support for `NVECTAAdTrackingSDK` and `NVECTASDK`.

## Version 1.0.1 _(September 28, 2026)_

This is the release of updated `NVECTASDK (v~1.0.1)` through `Swift Package Manager (SPM)`.

### Added

- Introducing `NVECTAAdTrackingSDK` to track IDFA as an optional dependency. If you app is using idfa or you want to track idfa you need to use this optional dependency along with your core dependency.

### Updated

- Updated `notifyvisitors (v~8.0.3)` framework to support `NVECTAAdTrackingSDK` and track IDFA via this new dependency only.
- Updated `NVECTASDK (v~1.0.1)` with remaining `notifyvisitors` functions to access via `NVECTASDK`
- bug fixes
- code optimisation and performance enhancement

## Version 1.0.0 _(August 26, 2026)_

This is the first release of `NVECTASDK` through `Swift Package Manager (SPM)`.

### Added

- Added Swift Package Manager support.
- Introduced `NVECTASDK` as the recommended Swift API.
- Added support for using the SDK through Swift Package Manager.

### Updated

- Internal event tracking optimisations
- Updated binary framework packaging for Swift Package Manager.
- bug fixes
- code optimisation and performance enhancement

### Migration

- Existing `notifyvisitors` integrations can continue using the existing APIs.
- New integrations are recommended to use `NVECTASDK`.
- Existing `CocoaPods` and `Manual XCFramework` users are recommended to migrate to `Swift Package Manager`.

For migration instructions:

- [CocoaPods → Swift Package Manager](./Documentation/Migration/CocoaPodsToSPM.md)
- [Manual XCFramework → Swift Package Manager](./Documentation/Migration/ManualToSPM.md)
