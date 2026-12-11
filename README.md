# Nosi release signing keys

Every Nosi download (https://meetnosi.com) has a SHA-256 file signed with two keys:
P-384 (ECDSA) and ML-DSA-87 (post-quantum). Both signatures must verify.
Public keys: https://meetnosi.com/keys/

SHA-256 fingerprints (`shasum -a 256 <file>.pub`):

| Key               | File                             | SHA-256                                                          |
| ----------------- | -------------------------------- | ---------------------------------------------------------------- |
| P-384             | nosi-release-p384.pub            | fc21e2f1af52b85ce6c34e28a551a578ea6a306844885f17acba9739d8c6b0f5 |
| ML-DSA-87         | nosi-release-mldsa87.pub         | e751bddf2c69363e6c2e74177eab043f44c174bb7333f14617636b6ee8321ac2 |
| Standby P-384     | nosi-release-standby-p384.pub    | 781847d6bf60901815851f65e753f613b753c74b7c86539a92974809d2e07ce6 |
| Standby ML-DSA-87 | nosi-release-standby-mldsa87.pub | 331205968f6af96988e148f3d85c2b5a471572728b3e85c1a2edd28f9d0860fe |

The standby keys are used only if the primary keys are lost or compromised.
A switch to them will be announced here.
If the fingerprints on meetnosi.com ever differ from this page, don't install.
