# BLUESTACKS-GEGAFF iOS starter

This is an initial SwiftUI UI prototype based on the extracted Android layout resources. It is not a complete port of the Android app's native behavior.

## Build on GitHub Actions
1. Upload the contents of this folder to the root of your GitHub repository (not the folder itself nested inside another folder).
2. Make sure the branch is named `main`.
3. Open Actions → Build iOS IPA → Run workflow, or push a commit to `main`.
4. Download the `BLUESTACKS-GEGAFF-IPA` artifact.
5. Import the unsigned IPA into ESIGN and sign it with your own valid certificate/profile.

Bundle identifier: `com.bs.mobile`

The IPA produced by this workflow is unsigned. ESIGN signing is a separate step. The current SwiftUI screen is a UI starter; Android-only behavior needs to be reimplemented for iOS.
