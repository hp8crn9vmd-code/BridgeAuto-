# DriveDeck update mirror

Public binary mirror of already published DriveDeck updates. Application sources are kept separately in a private repository. No signing keys or credentials are stored here.

Signed channel manifests are in the `channels` release. APKs use immutable `<channel-directory>-code<versionCode>` releases. Each mirror preserves the original manifest signature, APK size and SHA256. The signed primary URL remains unchanged; compatible DriveDeck versions resolve the GitHub APK as a fallback.

Object Storage and Yandex Disk remain available. Previous APK releases are retained.
