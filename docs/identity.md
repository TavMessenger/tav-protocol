# Tav identity architecture

Tav identities use separate Ed25519 signing and X25519 encryption key pairs. Tav IDs are derived from the public keys using BLAKE2b, a SHA-256-derived checksum and Base32 encoding. The checksum helps detect transcription errors; authentication requires cryptographic verification.

The display address is a shareable identifier, not a password or recovery secret. Public keys may be shared for communication. Private keys and recovery material must remain protected.

The current browser implementation recomputes a sender's address from supplied public keys before verifying message signatures. This binds the message signature to the claimed cryptographic identity, not to a verified real-world name.
