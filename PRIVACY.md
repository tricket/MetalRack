# Privacy manifest

MetalRackUI depends on MetalRackServices, whose SwiftPM resource bundle carries PrivacyInfo.xcprivacy for this SDK. It declares app-local preferences (CA92.1), elapsed-time button debouncing (35F9.1), and metadata for files under the host app cache directory (C617.1). No behavior changes are introduced. MetalRackScene and the renderer do not directly call required-reason APIs.

The manifest describes required API access; it does not certify the data-collection practices of optional network/social features or the host app. Hosts must audit enabled features and supply their own truthful data-collection/tracking declarations.

Evidence: Sources/MetalRackUI/Implementation/MRUtilities.m and MRSocialService.m use standardUserDefaults for host preferences; MRButton.m measures activation intervals with systemUptime; MRFileCache.m reads metadata only for its NSCachesDirectory files.

Apple: https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api
