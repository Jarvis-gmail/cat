# Clash.Meta (CMFA) — third_party/clash-meta

This directory is intended to hold the official Clash.Meta for Android APK (universal build) and metadata.

Selected release
- upstream project: MetaCubeX/ClashMetaForAndroid — https://github.com/MetaCubeX/ClashMetaForAndroid
- release tag: v2.11.30
- chosen asset: cmfa-2.11.30-meta-universal-release.apk
- download URL: https://github.com/MetaCubeX/ClashMetaForAndroid/releases/download/v2.11.30/cmfa-2.11.30-meta-universal-release.apk
- local path (once uploaded): /third_party/clash-meta/cmfa-2.11.30-meta-universal-release.apk

Notes and required actions
1. The APK is licensed under GNU GPL v3.0 (see COPYING at repository root). Distributing the binary requires offering the corresponding source code under GPL-3.0 terms.
2. This repo already has .gitattributes configured to use Git LFS for /third_party/clash-meta/*.apk. To actually add the APK you must push it via Git LFS from a local clone (instructions below).
3. SHA256 and exact file size are left blank here — they will be filled after the APK is uploaded or after I fetch the APK and compute them.

How to add the APK (recommended, from a local machine with Git LFS installed):

```bash
# 1. Install and initialize Git LFS (if not already)
git lfs install

# 2. Clone the repository
git clone https://github.com/Jarvis-gmail/cat.git
cd cat

# 3. Ensure .gitattributes includes the LFS pattern (it does)
cat .gitattributes

# 4. Download the APK locally (from upstream official release page)
curl -L -o third_party/clash-meta/cmfa-2.11.30-meta-universal-release.apk \
  https://github.com/MetaCubeX/ClashMetaForAndroid/releases/download/v2.11.30/cmfa-2.11.30-meta-universal-release.apk

# 5. Verify SHA256 (fill in the SHA printed here into the metadata file)
sha256sum third_party/clash-meta/cmfa-2.11.30-meta-universal-release.apk

# 6. Add and push via Git LFS
git add third_party/clash-meta/cmfa-2.11.30-meta-universal-release.apk
git commit -m "Add Clash.Meta v2.11.30 universal APK via Git LFS"
git push origin main
```

If you'd like me to fetch the APK and upload it, I can attempt to download it directly and compute SHA256, but the GitHub REST "asset download" endpoint isn't supported by my repo API tool; I can still fetch the direct release asset URL if you want me to try. If you prefer to upload yourself, after you push I will verify the file in the repo and update this README with the SHA256 and file size.

Metadata placeholder
- sha256: TODO
- file_size: TODO
- uploaded_by: TODO
- uploaded_at: TODO

License
- This APK is distributed under GPL-3.0-only. See /COPYING for the license text and README at repo root for the source-offer statement.
