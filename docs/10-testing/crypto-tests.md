# Testing — Crypto

> **Depends on:** `03-data/encryption.md`, `05-backend/modules/crypto.md` · **Version:** v1

Prove the encryption + erasure actually work.

- **Round-trip** — `encrypt(text, dek)` → `decrypt(ct, dek)` returns the original; the DEK is passed as a **bound parameter** (assert no key in the SQL string).
- **Crypto-shred** — after deleting the DEK, the stored ciphertext is **unrecoverable** (decrypt fails) — proving erasure is total.
- **Erasure** — `tests/integration/test_erasure.py` seeds every table that holds user data, deletes the account and checks that nothing is left; it fails for a table it does not know.
- **Isolation** — the app role **cannot read `data_keys`**; decryption only via the `SECURITY DEFINER` function.
- **Objects** — round-trip against a real S3-compatible store (SeaweedFS container); the store holds only ciphertext; a tampered object is refused; one user cannot read another's object; after the DEK is deleted no object key can be unwrapped.
- **Tokens** — connector tokens are recoverable only with the DEK (shred covers them).
- **Adapter conformance** — put, get, delete, delete by prefix across pages, and signed requests. The same test runs against R2 at M7, except the refused-delete case: R2 has no bucket policies to set it up.
- **No leakage** — assert no plaintext/keys appear in logs during these operations.
