# secure-vault-android

A small vault app for notes and credentials, built to show how sensitive data should be handled on Android.

Keys live in the Android Keystore (StrongBox where available), biometric unlock is bound to a `CryptoObject` rather than a boolean callback, and every decision is backed by a written threat model.

Work in progress — see [ROADMAP.md](ROADMAP.md).
