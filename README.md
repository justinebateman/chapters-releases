# Chapters — Releases

Public distribution mirror for **[Chapters](https://github.com/justinebateman/chapters)**,
an Expo/React Native ebook reader for self-hosted Calibre Web.

The source code lives in a private repo. This repo holds only the built
artifacts — the unsigned `.ipa` and a SideStore source manifest — published by
the private repo's `Release` workflow.

## Install / update via SideStore

Add this source in SideStore, then install Chapters and let it auto-update:

```
https://github.com/justinebateman/chapters-releases/releases/latest/download/apps.json
```

The IPA is unsigned; SideStore re-signs it on-device with your Apple ID.
