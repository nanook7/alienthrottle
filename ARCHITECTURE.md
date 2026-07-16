# PhotoProof Architecture

Privacy-first native iOS design for the PhotoProof proof of concept. Blockchain transactions are **out of scope** for the POC; anchoring is modeled behind a protocol so a future service can plug in without rewriting capture or storage.

## Design principles

1. **Local-first** — Image bytes and provenance stay on device unless the user explicitly exports a proof package.
2. **Honest claims** — Trust level and acquisition method are first-class data, never implied by UI alone.
3. **Hash as the integrity root** — SHA-256 of file bytes is the durable fingerprint; everything else is metadata about how those bytes were obtained.
4. **Protocol-shaped future** — Anchoring to a ledger is an optional later step behind `AnchoringService`, not a dependency of capture or hashing.
5. **Least privilege** — Camera permission only for Verified Capture; Photos permission only for Registered Import.

## Stack

| Concern | Technology | Role |
| --- | --- | --- |
| UI | SwiftUI | Capture, import, library of proofs, detail/verify screens |
| Direct capture | AVFoundation | Session, preview, photo output for Verified Capture |
| Import | PhotosUI (`PhotosPicker`) | User-selected library assets for Registered Import |
| Hashing | CryptoKit (`SHA256`) | Content digest of persisted file bytes |
| Persistence | SwiftData | Local `PhotoRecord`, `HashRecord`, `AnchorRecord` |
| Future anchoring | Protocol + stub | `AnchoringService` — no network/chain calls in POC |

```
┌─────────────────────────────────────────────────────────────┐
│                        SwiftUI App                          │
│  CaptureView │ ImportView │ ProofListView │ ProofDetailView │
└───────────────┬─────────────────────────────┬───────────────┘
                │                             │
        ┌───────▼────────┐            ┌───────▼────────┐
        │ CaptureService │            │  ImportService │
        │  (AVFoundation)│            │   (PhotosUI)   │
        └───────┬────────┘            └───────┬────────┘
                │                             │
                └──────────────┬──────────────┘
                               │
                       ┌───────▼────────┐
                       │  HashService   │
                       │ (CryptoKit)    │
                       └───────┬────────┘
                               │
                       ┌───────▼────────┐
                       │  SwiftData     │
                       │  PhotoStore    │
                       └───────┬────────┘
                               │
                       ┌───────▼────────────────┐
                       │ AnchoringService       │
                       │ (protocol; stub in POC)│
                       └────────────────────────┘
```
## Module responsibilities

### CaptureService (AVFoundation)

- Owns `AVCaptureSession` / photo output for in-app photography.
- Writes a stable file into the app sandbox (e.g. Application Support).
- Emits a result with file URL, capture timestamp, and `CaptureMethod.verifiedCapture`.
- Does not hash; hashing is a separate, auditable step on the written file.

### ImportService (PhotosUI)

- Presents `PhotosPicker` and loads the selected item as file data.
- Copies bytes into the app sandbox so later verification does not depend on the Photos library remaining unchanged.
- Emits a result with file URL, import timestamp, and `CaptureMethod.registeredImport`.

### HashService (CryptoKit)

- Reads file bytes (streaming preferred for large assets).
- Computes SHA-256; stores digest as hex (and optionally raw `Data`).
- Never claims semantic authenticity—only byte identity.

### PhotoStore (SwiftData)

- Inserts `PhotoRecord` + related `HashRecord`.
- Optionally creates a pending `AnchorRecord` when anchoring is requested later.
- Queries for list/detail/verify flows.

### AnchoringService (future)

```swift
protocol AnchoringService: Sendable {
    /// Submit a content hash for external anchoring. POC: no-op / in-memory stub.
    func submitAnchor(for hashRecordID: UUID) async throws -> AnchorSubmissionResult
    func refreshStatus(for anchorRecordID: UUID) async throws -> AnchorRecord
}
```

POC ships a `StubAnchoringService` that records intent locally and leaves `AnchorRecord.status` as `.notSubmitted` or `.stubPending` without network or wallet use.

## Data flow

### Verified Capture

1. User opens Capture → `CaptureService` starts camera session.
2. Shutter → photo data written to sandbox file.
3. `HashService` hashes file → `HashRecord`.
4. `PhotoStore` saves `PhotoRecord` with `captureMethod = .verifiedCapture`.
5. UI shows trust badge **Verified Capture** and hash fingerprint.

### Registered Import

1. User picks asset via PhotosUI.
2. Bytes copied to sandbox.
3. Hash + `PhotoRecord` with `captureMethod = .registeredImport`.
4. UI shows trust badge **Registered Import** (weaker claim).

### Verify (local)

1. Re-read sandbox file bytes.
2. Recompute SHA-256; compare to stored `HashRecord.digest`.
3. Match → “Unchanged since hashing.” Mismatch → “File no longer matches recorded hash.”

### Anchor (post-POC)

1. User opts in → `AnchoringService.submitAnchor`.
2. Persist transaction/receipt fields on `AnchorRecord`.
3. Verification UI may show “hash anchored” only when status is confirmed—still without upgrading acquisition trust level.

---

## Proposed Swift models

These are planning sketches for SwiftData / domain types. Field names may be adjusted at implementation time; semantics should not.

### CaptureMethod

```swift
enum CaptureMethod: String, Codable, Sendable {
    /// Image produced via in-app AVFoundation camera pipeline.
    case verifiedCapture
    /// Image selected from the user’s photo library (PhotosUI).
    case registeredImport
}
```

### PhotoRecord

```swift
import Foundation
import SwiftData

@Model
final class PhotoRecord {
    @Attribute(.unique) var id: UUID
    var createdAt: Date
    /// When the app finished writing the sandbox file (capture or import).
    var acquiredAt: Date
    var captureMethod: CaptureMethod
    /// Relative path under Application Support (not Photos local identifier alone).
    var relativeFilePath: String
    var fileByteCount: Int64
    var utiOrMimeType: String?
    /// Optional user note; not part of the hash.
    var userNote: String?

    @Relationship(deleteRule: .cascade, inverse: \HashRecord.photo)
    var hashRecord: HashRecord?

    @Relationship(deleteRule: .cascade, inverse: \AnchorRecord.photo)
    var anchorRecords: [AnchorRecord]

    init(
        id: UUID = UUID(),
        createdAt: Date = .now,
        acquiredAt: Date = .now,
        captureMethod: CaptureMethod,
        relativeFilePath: String,
        fileByteCount: Int64,
        utiOrMimeType: String? = nil,
        userNote: String? = nil
    ) {
        self.id = id
        self.createdAt = createdAt
        self.acquiredAt = acquiredAt
        self.captureMethod = captureMethod
        self.relativeFilePath = relativeFilePath
        self.fileByteCount = fileByteCount
        self.utiOrMimeType = utiOrMimeType
        self.userNote = userNote
        self.anchorRecords = []
    }
}
```

### HashRecord

```swift
import Foundation
import SwiftData

@Model
final class HashRecord {
    @Attribute(.unique) var id: UUID
    var algorithm: String          // e.g. "SHA256"
    var digestHex: String          // lowercase hex of digest
    var hashedAt: Date
    /// Byte count of the file at hash time (detect truncation/replace).
    var hashedByteCount: Int64

    var photo: PhotoRecord?

    init(
        id: UUID = UUID(),
        algorithm: String = "SHA256",
        digestHex: String,
        hashedAt: Date = .now,
        hashedByteCount: Int64
    ) {
        self.id = id
        self.algorithm = algorithm
        self.digestHex = digestHex
        self.hashedAt = hashedAt
        self.hashedByteCount = hashedByteCount
    }
}
```

### AnchorRecord

```swift
import Foundation
import SwiftData

enum AnchorStatus: String, Codable, Sendable {
    case notSubmitted
    case stubPending      // POC stub only
    case submitted        // future
    case confirmed        // future
    case failed           // future
}

@Model
final class AnchorRecord {
    @Attribute(.unique) var id: UUID
    var createdAt: Date
    var status: AnchorStatus
    /// Content digest that was (or will be) anchored — denormalized for export.
    var digestHex: String
    /// Future: chain identifier, tx id, merkle proof refs, etc.
    var chainID: String?
    var transactionID: String?
    var submittedAt: Date?
    var confirmedAt: Date?
    var lastError: String?

    var photo: PhotoRecord?

    init(
        id: UUID = UUID(),
        createdAt: Date = .now,
        status: AnchorStatus = .notSubmitted,
        digestHex: String,
        chainID: String? = nil,
        transactionID: String? = nil
    ) {
        self.id = id
        self.createdAt = createdAt
        self.status = status
        self.digestHex = digestHex
        self.chainID = chainID
        self.transactionID = transactionID
    }
}
```

**Hashing scope:** Hash the sandbox image file bytes only. Do not mix user notes or UI strings into the digest unless a future “proof package” format explicitly versioned that choice. Anchoring (when implemented) should commit to the same digest hex stored in `HashRecord`.

---

## Milestone plan (proof of concept)

### M0 — Planning (this branch)

- [x] Product README with trust levels
- [x] Architecture, models, threat model
- [ ] Stakeholder review of claims language

### M1 — App shell & storage

- Xcode project / SwiftUI app target (iOS 17+ recommended for SwiftData comfort)
- SwiftData container with `PhotoRecord`, `HashRecord`, `AnchorRecord`
- Empty proof list + detail placeholders
- File storage helper under Application Support

### M2 — Hashing & local verify

- `HashService` with CryptoKit SHA-256 (stream large files)
- Persist `HashRecord` after any acquisition
- Detail screen: show digest, recompute, match/mismatch

### M3 — Verified Capture

- AVFoundation preview + capture
- Sandbox write → hash → save as `.verifiedCapture`
- Clear **Verified Capture** labeling in UI

### M4 — Registered Import

- PhotosUI picker → copy → hash → save as `.registeredImport`
- Clear **Registered Import** labeling; never imply camera witness

### M5 — Anchoring seam (no chain)

- `AnchoringService` protocol + `StubAnchoringService`
- Optional “Prepare anchor” action creating `AnchorRecord` in stub state
- UI copy: anchoring not live; no blockchain transactions

### M6 — POC hardening & demo

- Export a simple proof summary (JSON: method, timestamps, digest, verify result)
- Permission and failure-path polish
- Internal demo script distinguishing the two trust levels
- Explicit “what we don’t claim” screen or footer in proof detail

**Out of POC:** wallet connect, RPC, smart contracts, gas, merkle batching, server-side relays, AI detection, cloud backup of originals.

---

## Threat model

### Assets

| Asset | Sensitivity |
| --- | --- |
| Sandbox image files | High (user content) |
| Hash + provenance metadata | Medium–high (integrity claims) |
| Device camera / library access | High (permission abuse) |
| Future anchor receipts | Medium (public correlation if on-chain) |

### Trust boundaries

1. **Sensor / OS camera stack** — PhotoProof trusts Apple’s camera APIs to deliver frames from the capture pipeline; it cannot independently audit firmware or ISP behavior.
2. **Photos library** — Outside the app; imports are user-selected blobs with unknown history.
3. **App sandbox & SwiftData** — Trusted if the device is not compromised; a jailbroken or malware-controlled device can lie.
4. **User / verifier** — May misunderstand “Verified Capture” as “true photo”; product language must prevent that.
5. **Future chain / anchoring service** — Can timestamp or publicly commit a hash; cannot upgrade acquisition trust.

### What the app **can** prove (given an uncompromised device and genuine app binary)

| Claim | Verified Capture | Registered Import |
| --- | --- | --- |
| App obtained bytes via in-app camera capture flow | Yes | No |
| App obtained bytes from a user library selection | No | Yes |
| Stored file still matches SHA-256 recorded at acquisition | Yes, if verify passes | Yes, if verify passes |
| Acquisition time as recorded by the app clock | Best-effort local timestamp | Best-effort local timestamp |
| Hash was later submitted to an anchor (future) | Only if `AnchorRecord` confirms | Only if `AnchorRecord` confirms |

### What the app **cannot** prove

- That a photograph depicts a real-world event truthfully (staging, selective framing, deep context).
- That an image is or is not AI-generated, partially synthetic, or adversarially manipulated upstream of hashing.
- That a Registered Import was originally shot on this device or at any particular time/place.
- That EXIF/GPS (if present) is correct or untampered before import.
- That the binary running on the phone is the audited build (without separate app attestation, which is out of scope for POC).
- That a compromised OS, hooked camera API, or malicious profile did not substitute image bytes before hash.
- That blockchain confirmation (future) proves anything about scene authenticity—only that a digest existed at anchor time.

### Adversary sketches

| Adversary | Goal | Mitigation / residual risk |
| --- | --- | --- |
| Casual editor | Alter file after hashing and claim same proof | Local re-hash detect; residual: replace entire record DB + file |
| Misleading importer | Import AI art as if captured | Trust level label; residual: social misuse of screenshots |
| Malicious app clone | Fake “Verified Capture” UI | Distribution/signing outside this doc; residual: sideload |
| Device owner | Forge local SwiftData | Local proofs are self-attestation; future anchor only freezes hash, not honesty of capture flag |
| Overclaiming marketing | Sell as “anti-AI truth” | Docs + in-app disclaimers; strongest claim = witnessed acquisition + unchanged bytes |

### Security & privacy controls (POC)

- No upload of image bytes by default.
- Hash digests are not secret; treat them as identifying fingerprints if shared.
- Camera/Photos usage strings must describe provenance recording accurately.
- Stub anchoring must not collect wallet seeds or send digests off-device in the POC.

### Claims language (normative)

**Allowed:** “PhotoProof witnessed acquisition from the iPhone camera pipeline and the file is unchanged since SHA-256 hashing.”

**Allowed:** “PhotoProof hashed a library import; the file is unchanged since hashing. PhotoProof did not witness the original capture.”

**Disallowed:** “This photo is real.” / “Not AI.” / “Tamper-proof forever.” / “Court-admissible by default.”

---

## Open questions

1. Exact file container for capture (HEIC vs JPEG) and whether recompression is ever allowed after hash (default: **never** re-encode after `HashRecord` is written).
2. Whether proof export includes a thumbnail (derived bytes must not be confused with the hashed original).
3. Which chain / batching strategy for post-POC `AnchoringService` (explicitly undecided here).
4. Optional Apple App Attest / DeviceCheck later to strengthen “genuine app binary” — not required for POC.

## Summary

PhotoProof’s POC architecture is a SwiftUI client that captures with AVFoundation or imports with PhotosUI, fingerprints files with CryptoKit SHA-256, stores provenance in SwiftData, and keeps blockchain anchoring behind a protocol with a local stub. Integrity claims stop at **witnessed acquisition path + byte immutability since hash**; they never assert objective reality or non-AI authorship.
