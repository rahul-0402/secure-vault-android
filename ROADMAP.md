# Roadmap

## Milestone 1 — Threat model first
- [ ] `docs/threat-model.md`: assets, attackers (lost device, malware, rooted device, backup extraction), mitigations, explicit non-goals
- [ ] Project setup using [android-build-logic](https://github.com/rahul-0402/android-build-logic) conventions

## Milestone 2 — Crypto
- [ ] Keystore-backed AES-GCM key, StrongBox when available, `setUserAuthenticationRequired`
- [ ] Encrypted storage for vault items (envelope encryption: per-item data keys wrapped by the Keystore key)
- [ ] Key invalidation handling when biometrics change

## Milestone 3 — Authentication
- [ ] BiometricPrompt with `CryptoObject` (decrypt only succeeds after a real authentication)
- [ ] Device-credential fallback, lockout handling
- [ ] Auto-lock on background with configurable timeout

## Milestone 4 — Hardening
- [ ] `FLAG_SECURE` on sensitive screens, no secrets in logs or recents
- [ ] Backup rules excluding vault data, `allowBackup` reasoning in docs
- [ ] Play Integrity / root signals as risk input (not a hard block — documented why)
- [ ] Clipboard auto-clear for copied secrets

## Milestone 5 — Proof
- [ ] Unit tests for crypto wrappers, instrumented tests for Keystore paths
- [ ] Security checklist mapped to OWASP MASVS in the README
- [ ] v1.0.0 release with APK
