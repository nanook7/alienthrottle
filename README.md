# PhotoProof

PhotoProof is a privacy-first native iOS app that records **how** an image entered the device’s custody and whether that file is still identical to the bytes that were hashed.

It does **not** claim that a photograph is objectively “real,” authentic in the real world, or free of AI generation. The strongest claim PhotoProof makes is:

> The app witnessed image acquisition from a declared source (in-app camera or library import), computed a cryptographic hash of the resulting file, and can later show that the stored file still matches that hash.

Blockchain anchoring is planned as a later integrity layer. This repository’s planning phase does **not** implement on-chain transactions.

## Trust levels

PhotoProof distinguishes two trust levels. Both produce a durable local record and a content hash; they differ in what the app can assert about acquisition.

### 1. Verified Capture

Photographed **directly inside the app** using the iPhone camera pipeline (AVFoundation).

**What this level asserts**

- PhotoProof controlled the capture session and received image data from the device camera pipeline.
- Immediately after capture, the app hashed the resulting file (SHA-256) and stored provenance metadata locally.
- Later verification can prove the file bytes have not changed since that hash.

**What this level does not assert**

- That the scene itself was not staged, edited in-camera (where hardware allows), or otherwise misleading.
- That the image was not AI-generated or composited before or after leaving the camera sensor path in ways the OS does not expose.
- That any third party should treat the image as courtroom-grade evidence without additional process.

### 2. Registered Import

Selected from the user’s **photo library** (PhotosUI).

**What this level asserts**

- The user presented an existing library asset to PhotoProof.
- PhotoProof hashed the imported file bytes and recorded that the source was a library import, not an in-app capture.
- Later verification can prove those bytes have not changed since hashing.

**What this level does not assert**

- That PhotoProof witnessed the original capture.
- Anything about when, where, or how the photo was originally created.
- That the image is unmodified relative to some earlier “original” outside this app’s record.

Registered Import is intentionally weaker than Verified Capture. The UI and exported proofs must surface that difference clearly.

## Product goals (proof of concept)

- Capture or import a photo on-device.
- Hash the file with CryptoKit (SHA-256).
- Persist records with SwiftData (local only for the POC).
- Show trust level, capture/import time, and hash status in a simple SwiftUI UI.
- Leave a clean seam for a future blockchain anchoring service (protocol + stub; no live transactions in the POC).

## Non-goals (this phase)

- Submitting transactions to any blockchain network.
- Claiming AI-detection or “real photo” classification.
- Cloud sync, accounts, or remote storage of image bytes.
- Cross-device attestation beyond what local records and (later) anchors can support.

## Documentation

| Document | Contents |
| --- | --- |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | SwiftUI architecture, models, milestone plan, threat model |

## Status

Planning branch only. Implementation will follow the milestone plan in `ARCHITECTURE.md`.
