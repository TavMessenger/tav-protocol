# Encrypted communication

The v5.0.10 browser engine uses X25519 key agreement, HKDF-SHA-256 and AES-256-GCM for current message envelopes. Ed25519 signatures authenticate the envelope. Receivers verify the sender address and signature before decrypting.

Random salt and nonce values are generated for new envelopes. The current design uses static identity encryption keys; per-message randomness alone does not establish forward secrecy.

This overview describes message envelopes, not all application traffic, metadata, calls or device synchronization. Independent security review and interoperability tests remain necessary.
