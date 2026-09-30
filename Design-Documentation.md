## Document Revision History

| Version | Date | Key changes |
|----|----|----|
| 0.1 | 2026-09-30 | Initial draft: system architecture, external libraries, architectural decisions, Android app structure and module interfaces, class diagrams, data models, state machines, protocols and APIs, algorithms, database schema, implementation decisions, module ownership, and the Iteration 1 build order. The shared contracts (interfaces, models, messages, API) are also in `android/`. |

Audience: the development team. **TBD** marks an open decision. The **When** columns show the iteration in which a part is built. Requirement IDs (FR-, NFR-) refer to the Requirements and Specifications page. Testing plans are in the Testing Documentation.

**Decided (2026-09-30):** XML Views with ViewBinding and the Navigation component · FastAPI (Python) server · package `com.lastpenguin.pix` · minSdk 29 (Android 10), target and compile SDK 36.

**Still open**

| Decision | Current proposal | Owner | Decide by |
|----|----|----|----|
| WebRTC build for Android | A maintained prebuilt of libwebrtc (Google no longer publishes an official Android artifact) | Real-time | 10/2 |
| Server hosting | Iteration 1: a laptop on the test Wi-Fi or a small cloud VM. Iteration 2: a public cloud VM (needed for cellular). | Server/AI/Sync | 10/2 |
| Image-editing API | Chosen in the backend task with the criteria in 2.6.3 | Server/AI/Sync | 10/2 |
| Sign-in method, database, TURN hosting | Google sign-in; PostgreSQL; self-hosted coturn | Team | Start of It 2 |

**Contents**

- [1. System Design](#1-system-design)
  - [1.1 System Architecture](#11-system-architecture)
  - [1.2 External libraries and services](#12-external-libraries-and-services)
  - [1.3 Architectural decisions](#13-architectural-decisions)
- [2. Design Details](#2-design-details)
  - [2.1 Android app structure](#21-android-app-structure)
  - [2.2 Class diagrams](#22-class-diagrams)
  - [2.3 Data models](#23-data-models)
  - [2.4 State machines](#24-state-machines)
  - [2.5 Protocols and APIs](#25-protocols-and-apis)
  - [2.6 Algorithms and AI components](#26-algorithms-and-ai-components)
  - [2.7 Database (It 2)](#27-database-it-2)
  - [2.8 Implementation decisions](#28-implementation-decisions)
  - [2.9 Module ownership and build order](#29-module-ownership-and-build-order)
  - [2.10 Repository and branches](#210-repository-and-branches)
- [3. Design Patterns (Iteration 5)](#3-design-patterns-iteration-5)

## 1. System Design

### 1.1 System Architecture

#### 1.1.1 High-level architecture

Pix is one Android app that runs in two roles, **photographer** and **subject**, plus a small **Pix server**. The system separates a **control plane** from a **media plane**:

- **Control plane (client-server).** The server connects the two phones (signaling), forwards pose-generation requests to the external API, and, from Iteration 2, stores accounts and friends and sends invitations.
- **Media plane (peer-to-peer).** The live video and all control messages go directly between the two phones over WebRTC. A TURN relay forwards the encrypted traffic only when no direct path exists, for example on cellular networks.

![High-level architecture](images/design_architecture.png)

*Figure 1. High-level architecture. Solid parts exist in Iteration 1; dashed parts (database, push notifications, TURN relay) are added in Iteration 2. In Iteration 1 both phones are on the same Wi-Fi, and the server runs only the signaling hub and the pose proxy.*

#### 1.1.2 Components and interfaces

| Component | Runs on | Responsibility | Interfaces | When |
|----|----|----|----|----|
| **Pix app, photographer role** | Android | Owns the camera. Builds and edits the guide, captures photos, requests pose generation, streams video, and applies remote commands. | CameraX; ML Kit; WebRTC (sends video); data channels; REST; signaling | It 1 |
| **Pix app, subject role** | Android | Shows the live video with a locally drawn copy of the guide and sends zoom and shutter requests. | WebRTC (receives video); data channels; signaling | It 1 |
| **Signaling hub** | Pix server | Creates sessions (room code or accepted invitation) and relays SDP offers, answers, and ICE candidates. It never sees media. | WebSocket, JSON (2.5.2) | It 1 |
| **Pose proxy** | Pix server | Holds the API key, validates and resizes the scene photo, calls the image-editing API with a template prompt, and enforces the 25 s upstream timeout and rate limits. | REST `POST /api/v1/poses` (2.5.3) | It 1 |
| **Accounts, friends, invitations** | Pix server | Sign-in, Pix IDs, friend requests, the friend list with online status, and invitations with a 30 s expiry. | REST (2.5.3); database (2.7); FCM | It 2 |
| **Database** | Pix server | Stores users, devices, friend requests, friendships, and invitations. Sessions and presence stay in memory. | SQL | It 2 |
| **TURN relay** | Pix server | Relays encrypted media when a direct connection fails. Credentials are short-lived. | TURN over UDP/TCP/TLS | It 2 |
| **Firebase Cloud Messaging** | Google | Delivers invitations and friend requests to phones even when Pix is closed. | FCM HTTP v1 API | It 2 |
| **Image-editing API** | External | Generates the same person in the same scene with a different pose. | Vendor HTTPS API (**TBD**) | It 1 |

#### 1.1.3 Key data flows

| Flow | Path | Transport | Latency budget |
|----|----|----|----|
| **Reference photo → guide** | Photo picker → downscale → ML Kit segmentation → cutout and outline → guide store | On device only | ≤ 2 s (NFR-3) |
| **Pose generation** | Camera frame → JPEG (EXIF removed) → 4 parallel requests → pose proxy → image API → candidates → reference flow | HTTPS | First ≤ 20 s, all ≤ 30 s (NFR-4) |
| **Session setup** | Room code (It 1) or invitation (It 2) → signaling → SDP and ICE exchange → peer connection | WSS, then WebRTC | ≤ 10 s after Join or Accept (NFR-9) |
| **Live view** | CameraX frames → I420 → WebRTC encoder → peer → subject renderer | SRTP (P2P or TURN) | ≤ 0.5 s Wi-Fi, ≤ 0.8 s relay (NFR-5) |
| **Guide sync** | Guide store (photographer) → `guide.state` → subject's guide store → overlay | Data channel | ≤ 0.3 s (NFR-7) |
| **Remote zoom / shutter** | Subject → request → permission check → CameraX → echo of the applied state | Data channel | Zoom ≤ 0.5 s; capture ≤ 1 s after countdown (NFR-7) |

#### 1.1.4 Main sequences

**Session setup with a room code** (It 1)

```mermaid
sequenceDiagram
  autonumber
  participant P as Photographer app
  participant SV as Signaling hub
  participant S as Subject app
  P->>SV: room.create
  SV-->>P: room.created (code, sessionId, iceServers)
  Note over P: shows the 6-digit code
  S->>SV: room.join (code)
  SV-->>S: session.joined (sessionId, role SUBJECT)
  SV-->>P: peer.joined
  P->>SV: signal (offer SDP)
  SV->>S: signal (offer SDP)
  S->>SV: signal (answer SDP)
  SV->>P: signal (answer SDP)
  Note over P,S: ICE candidates are relayed the same way
  P-)S: data channels open, then hello and camera.capabilities
  P-)S: guide.image chunks and guide.state
  P-)S: video track
```

*Figure 2. Connecting two phones with a room code. The photographer always creates the offer.*

**Session setup with an invitation** (It 2)

```mermaid
sequenceDiagram
  autonumber
  participant P as Photographer app
  participant SV as Pix server
  participant F as FCM
  participant S as Subject app
  P->>SV: POST /invitations (toUserId, allowRemoteControl)
  SV-->>P: 201 (invitationId, expiresAt = now + 30 s)
  SV->>F: data message (invitationId, from)
  F->>S: notification "Dongje invites you to shoot together"
  S->>SV: POST /invitations/:id/accept
  SV-->>S: sessionId, iceServers with TURN credentials
  SV-->>P: invitation.accepted (sessionId) over WebSocket
  P->>SV: session.join (sessionId)
  S->>SV: session.join (sessionId)
  Note over P,S: Offer, answer, and ICE exchange as in Figure 2. TURN is used only if direct paths fail.
  P-)S: video and data channels
```

*Figure 3. Inviting a friend over Wi-Fi or cellular data. Only the entry point differs from Iteration 1; the session and peer connection code is shared.*

**Remote shutter with countdown** (It 1; countdown in It 2)

```mermaid
sequenceDiagram
  participant S as Subject app
  participant P as Photographer app
  participant C as CameraX
  S->>P: camera.shutter.request (requestId, countdown 3)
  alt remote control blocked
    P-->>S: camera.shutter.result (ok false, NOT_ALLOWED)
  else allowed
    loop remaining = 3, 2, 1
      P-->>S: camera.countdown (requestId, remaining)
    end
    P->>C: takePicture to MediaStore
    C-->>P: saved (uri)
    P-->>S: camera.shutter.result (ok true)
    Note over P: shows "Junhyeong took a photo"
  end
```

*Figure 4. The photographer's phone owns the timer and the capture. If the session drops during the countdown, the capture is cancelled.*

#### 1.1.5 Architectural patterns

- **System level: client-server plus peer-to-peer.** The server handles discovery, accounts, and AI calls. Real-time media never passes through our application code on the server.
- **App level: MVVM with unidirectional data flow.** Fragments with XML layouts (ViewBinding) render immutable UI state from a ViewModel (`StateFlow`) and send user events back to it. ViewModels call repositories and managers, which wrap CameraX, ML Kit, WebRTC, and the network. This keeps camera and network code out of the UI, so each part can be tested and replaced on its own.
- **Single source of truth per session.** The photographer's phone owns the camera state and the guide state. The subject's phone keeps a mirror that is updated only by messages. Subject actions are *requests* that the photographer applies and then confirms.

### 1.2 External libraries and services

| Library / service | Used for | Where | When |
|----|----|----|----|
| Kotlin, Coroutines, Flow | Language; background work; streams of state and messages | App | It 1 |
| AppCompat, Material Components, Fragment, Navigation component, ViewBinding, Lifecycle ViewModel | XML screens, the navigation graph, state that survives rotation | App | It 1 |
| CameraX 1.6 (`core`, `camera2`, `lifecycle`, `view` for PreviewView) | Preview, ImageCapture, ImageAnalysis (frames for streaming), zoom, focus, exposure | App | It 1 |
| ML Kit Subject Segmentation (Google Play services) | On-device foreground bitmap and confidence mask for the cutout and outline | App | It 1 |
| WebRTC for Android (prebuilt, **TBD**) | Peer connection, H.264/VP8 video, two data channels, ICE | App | It 1 |
| OkHttp (+ Retrofit for REST) | WebSocket signaling and HTTPS requests | App | It 1 |
| kotlinx.serialization (JSON) | Data channel, signaling, and REST payloads | App | It 1 |
| Jetpack DataStore | Small preferences: consent given, countdown on/off, last zoom | App | It 1 |
| Firebase Cloud Messaging | Invitation and friend-request notifications | App, server | It 2 |
| Credential Manager (Sign in with Google) | Sign-in that returns a Google ID token, which the server verifies (**TBD**) | App, server | It 2 |
| FastAPI, Uvicorn, pydantic-settings, Pillow (Python) | One process that serves WebSocket signaling and the REST API; settings from environment variables; image resizing | Server | It 1 |
| PostgreSQL | Users, friends, devices, invitations | Server | It 2 |
| coturn | TURN relay with time-limited credentials (shared-secret REST scheme) | Server | It 2 |
| Image-editing API (**TBD**) | Pose candidate generation | Server | It 1 |

### 1.3 Architectural decisions

| ID | Decision | Why | Rejected alternative |
|----|----|----|----|
| AD-1 | **Generate poses with an external image-editing API, called through our server** | On-device generative models have no supported Android path and are too heavy for the semester. Calling through the server keeps the API key out of the app and lets us switch vendors or rate-limit in one place. Cost: network dependency and per-request fees, so generation runs only on request. | On-device model (DreamLite); calling the API directly from the app |
| AD-2 | **Segment the reference on the device (ML Kit)** | Fast (≤ 2 s), free, works offline, and the reference photo never leaves the phone (FR-2.6). It runs once per reference. | Segmentation on the server or inside the image API |
| AD-3 | **Peer-to-peer media with WebRTC; the server only does signaling** | Lowest latency for the live view, no media-server cost, end-to-end encryption. WebRTC also provides congestion control and adaptive quality (NFR-6). | Media server (SFU); sending JPEG frames over WebSocket |
| AD-4 | **CameraX is the only camera owner and feeds frames to WebRTC** | Only one client can open the camera. CameraX gives us capture, zoom, focus, and exposure for remote control, and one viewport for preview, capture, and streaming, so all three show the same framing. | WebRTC's built-in camera capturer |
| AD-5 | **Two data channels: *realtime* (unordered, no retransmission) and *reliable* (ordered)** | Continuous values (guide position, zoom) need only the latest value, and retransmitting stale ones adds lag. Images, commands, and results must arrive exactly once. Both reuse the existing peer connection, so there is no server round trip. | One reliable channel; relaying messages through the server |
| AD-6 | **Each phone draws the guide itself; only the image (once) and small state updates are sent** | The guide stays sharp on the subject's phone. It never enters the video or the saved photo. Updates are a few bytes, and the subject can view the guide style it prefers later. | Burning the overlay into the video stream; mirroring the photographer's screen |
| AD-7 | **The photographer's phone is the single source of truth for camera and guide state** | Avoids conflicting edits: subject actions are requests; the photographer applies them in arrival order and echoes the applied value, so the later change wins and both phones agree (FR-7.6). | Shared editing on both phones |
| AD-8 | **One session abstraction with pluggable entry points (room code now, invitation later)** | Iteration 1 tests the riskiest part (streaming and sync) without accounts. In Iteration 2 only the entry point changes: an accepted invitation yields a `sessionId`, just like a room code does. | Building accounts and invitations first |
| AD-9 | **Invitations are delivered by FCM push** | Android limits background network connections, so a closed app cannot keep a WebSocket open. FCM wakes the app and shows the notification (FR-6.1). | A persistent background socket or polling |
| AD-10 | **TURN relay for connections across networks** | Carrier networks often use NAT types where STUN alone fails. A relay makes cellular connections reliable (NFR-10). It carries only encrypted traffic. | STUN only |
| AD-11 | **One app for both roles** | Friends swap roles between shots. One codebase and one install, with the role chosen per session. | A separate viewer app for the subject |
| AD-12 | **Fixed 3:4 frame, shown whole (fit) on both phones** | 3:4 is the sensor's native ratio, so photos keep full resolution. Showing the whole frame on both phones means guide coordinates map identically and what you see is what is captured. | Full-screen 9:16 with cropping |

## 2. Design Details

### 2.1 Android app structure

```mermaid
flowchart TB
  subgraph UI["UI layer: Fragments with XML layouts"]
    C1["Camera"] --- C2["Add guide · Reference confirm"] --- C3["Generating · Pick a pose"] --- C4["Friends · Invite · Room code"] --- C5["Subject view"]
  end
  subgraph VM["ViewModels: StateFlow of UI state"]
    V1["CameraViewModel"] --- V2["ReferenceViewModel"] --- V3["GenerationViewModel"] --- V4["SessionViewModel"] --- V5["SubjectViewModel"]
  end
  subgraph DOM["Managers and repositories"]
    D1["CameraController"] --- D2["GuideRepository"] --- D3["ReferenceGuideMaker"] --- D4["PoseGenerator"] --- D5["SessionManager"] --- D6["GuideSyncer · RemoteControlHandler"]
  end
  subgraph SRC["Platform and network"]
    S1["CameraX"] --- S2["ML Kit"] --- S3["WebRTC"] --- S4["OkHttp · Retrofit"] --- S5["DataStore · MediaStore"]
  end
  UI --> VM --> DOM --> SRC
```

*Figure 5. Layers of the Android app. Each layer depends only on the layer below it.*

**Package layout.** Files marked \* already exist in `android/` as shared contracts; the owners create the rest.

```text
android/app/src/main/java/com/lastpenguin/pix/
├─ MainActivity*
├─ ui/          camera/, guide/, generation/, session/: one Fragment and ViewModel per wireframe screen
├─ camera/      CameraController*, CameraXController, PhotoSaver
├─ guide/       GuideModels*, GuideRepository*, ReferenceGuideMaker*,
│               GuideGeometry, SubjectSegmenter, OutlineExtractor, overlay view
├─ generation/  GenerationModels*, PoseGenerator*, RemotePoseGenerator
├─ session/     SessionModels*, SessionManager*, RtcSessionManager, SignalingClient,
│               GuideSyncer, RemoteControlHandler
│  ├─ protocol/  SessionMessage*, message codec, channel routing
│  └─ signaling/ SignalMessage*
├─ account/     (It 2) AccountRepository, FriendsRepository, InvitationRepository, PixMessagingService
└─ core/        network/PixApi*, network/ApiModels*, dependency wiring, timing logs
```

#### Module interfaces

These interfaces are the contracts between owners. Each owner starts with a fake implementation (for example, a `FakeSessionManager` that echoes messages), so that UI and sync work can begin before the real module is ready.

```kotlin
interface CameraController {
    val capabilities: StateFlow<CameraCapabilities?>
    val zoom: StateFlow<Float>                        // zoom ratio actually applied
    fun bind(owner: LifecycleOwner, surface: Preview.SurfaceProvider)
    fun setZoom(ratio: Float)                          // clamped to [minZoom, maxZoom]
    fun focusAt(x: Float, y: Float)                    // normalized frame point (It 2)
    suspend fun takePhoto(): Result<Uri>               // full resolution, Pictures/Pix, no overlay
    suspend fun grabFrame(): Result<Bitmap>            // latest frame, upright: the scene photo (FR-4.1)
    fun setFrameSink(sink: FrameSink?)                 // null stops streaming frames
}
fun interface FrameSink { fun onFrame(image: ImageProxy) }   // must copy the image and close it before returning

interface ReferenceGuideMaker {                         // fails with NoPersonFoundException (FR-2.4)
    suspend fun make(source: Uri): Result<ReferenceGuide>                        // gallery photo
    suspend fun make(bitmap: Bitmap, source: GuideSource): Result<ReferenceGuide> // pose candidate
}

interface GuideRepository {
    val guide: StateFlow<ReferenceGuide?>
    val state: StateFlow<GuideState>
    val changes: SharedFlow<GuideChange>               // every applied change, for GuideSyncer
    fun setGuide(guide: ReferenceGuide?)                 // null removes the guide
    fun update(final: Boolean, change: (GuideState) -> GuideState)   // final = gesture ended
}

interface PoseGenerator {
    suspend fun templates(): List<PoseTemplate>                     // GET /pose-templates
    fun generate(scene: Bitmap, templates: List<PoseTemplate>, seed: Long): Flow<CandidateEvent>   // one event per template
}

interface SessionManager {
    val state: StateFlow<SessionState>
    val incoming: Flow<SessionMessage>
    suspend fun start(entry: SessionEntry, role: Role)
    fun send(message: SessionMessage)                   // ChannelRouter picks realtime or reliable
    fun videoSink(): FrameSink                          // photographer: pass to CameraController
    suspend fun leave(reason: EndReason = EndReason.LEFT)
}
```

### 2.2 Class diagrams

The diagrams show the main classes and their responsibilities. They are not complete UML.

```mermaid
classDiagram
  direction LR
  class CameraViewModel {
    +uiState StateFlow~CameraUiState~
    +onShutter()
    +onZoomChip(ratio)
    +onGuideGesture(pan, zoom, final)
  }
  class CameraController {
    <<interface>>
    +capabilities StateFlow
    +bind(owner, surface)
    +setZoom(ratio)
    +takePhoto() Result~Uri~
    +grabFrame() Result~Bitmap~
    +setFrameSink(sink)
  }
  class CameraXController {
    -preview Preview
    -imageCapture ImageCapture
    -analysis ImageAnalysis
    -viewPort ViewPort
  }
  class PhotoSaver {
    +outputOptions() OutputFileOptions
  }
  class GuideRepository {
    +guide StateFlow~ReferenceGuide~
    +state StateFlow~GuideState~
    +setGuide(guide)
    +update(final, change)
  }
  class ReferenceGuideMaker {
    +make(uri) Result~ReferenceGuide~
  }
  class SubjectSegmenter {
    +segment(bitmap) Result~Segmentation~
  }
  class OutlineExtractor {
    +extract(mask, stroke) Bitmap
  }
  class GuideGeometry {
    +frameToView(p, frame, view) Offset
    +viewToFrame(p, frame, view) Offset
    +clamp(state, aspect) GuideState
  }
  class GuideOverlayView {
    <<View>>
    +render(guide, state)
    +editable Boolean
  }
  CameraViewModel --> CameraController
  CameraViewModel --> GuideRepository
  CameraXController ..|> CameraController
  CameraXController --> PhotoSaver
  ReferenceGuideMaker --> SubjectSegmenter
  ReferenceGuideMaker --> OutlineExtractor
  CameraViewModel ..> GuideOverlayView : renders state
  GuideOverlayView ..> GuideGeometry : maps
```

*Figure 6. Camera and guide classes*

```mermaid
classDiagram
  direction LR
  class SessionManager {
    <<interface>>
    +state StateFlow~SessionState~
    +incoming Flow~SessionMessage~
    +start(entry, role)
    +send(message)
    +videoSink() FrameSink
    +leave(reason)
  }
  class RtcSessionManager {
    -scope serial CoroutineScope
    -reconnectDeadline Long
  }
  class SignalingClient {
    +connect(url, token)
    +send(signal)
    +events Flow~SignalEvent~
  }
  class PeerConnectionClient {
    +createOffer() Sdp
    +applyRemote(sdp)
    +addIceCandidate(candidate)
    +restartIce()
    +realtime DataChannel
    +reliable DataChannel
  }
  class CameraFrameSource {
    +onFrame(image)
  }
  class MessageCodec {
    +encode(message) String
    +decode(text) SessionMessage
  }
  class ChannelRouter {
    +channelFor(message) Channel
  }
  class GuideSyncer {
    +startAsSender()
    +startAsReceiver()
  }
  class RemoteControlHandler {
    +allowed StateFlow~Boolean~
    +handle(request)
  }
  class SubjectViewModel {
    +uiState StateFlow~SubjectUiState~
    +onZoomChip(ratio)
    +onTakePhoto()
  }
  RtcSessionManager ..|> SessionManager
  RtcSessionManager --> SignalingClient
  RtcSessionManager --> PeerConnectionClient
  RtcSessionManager --> MessageCodec
  RtcSessionManager --> ChannelRouter
  PeerConnectionClient --> CameraFrameSource : video source
  CameraFrameSource ..|> FrameSink
  GuideSyncer --> SessionManager
  GuideSyncer --> GuideRepository
  RemoteControlHandler --> SessionManager
  RemoteControlHandler --> CameraController
  SubjectViewModel --> SessionManager
  SubjectViewModel --> GuideRepository
```

*Figure 7. Session, synchronization, and remote-control classes*

```mermaid
classDiagram
  direction LR
  class GenerationViewModel {
    +uiState StateFlow~GenerationUiState~
    +start(scene)
    +retry()
    +cancel()
    +select(templateId)
  }
  class PoseGenerator {
    <<interface>>
    +generate(scene, templates) Flow~CandidateEvent~
  }
  class RemotePoseGenerator {
    -api PixApi
    -timeoutMs 30000
  }
  class PixApi {
    <<Retrofit>>
    +createPose(image, templateId, seed)
    +templates()
    +invitations(...)
  }
  class AccountRepository {
    +me StateFlow~User~
    +signIn(idToken)
    +setPixId(id)
  }
  class FriendsRepository {
    +friends StateFlow~List~
    +search(pixId)
    +request(userId)
    +respond(requestId, accept)
  }
  class InvitationRepository {
    +invite(userId, allowRemote)
    +accept(id) SessionEntry
    +decline(id)
    +cancel(id)
  }
  class PixMessagingService {
    <<FirebaseMessagingService>>
    +onMessageReceived(msg)
    +onNewToken(token)
  }
  GenerationViewModel --> PoseGenerator
  RemotePoseGenerator ..|> PoseGenerator
  RemotePoseGenerator --> PixApi
  AccountRepository --> PixApi
  FriendsRepository --> PixApi
  InvitationRepository --> PixApi
  PixMessagingService --> InvitationRepository
```

*Figure 8. Pose generation and account classes. The account classes are added in Iteration 2.*

**Server modules.** One process with these modules (independent of the framework choice):

| Module | Responsibility | When |
|----|----|----|
| `signaling` | WebSocket hub; `SessionRegistry` (in-memory map of sessionId → up to two peers, room codes, and TTLs); relays `signal` messages | It 1 |
| `poses` | `PoseController` (validation, resizing, EXIF removal); an `ImageEditProvider` interface with one adapter per vendor; the template catalog; rate limiting | It 1 |
| `auth` | Verifies Google ID tokens; issues and verifies Pix access tokens (JWT) | It 2 |
| `users`, `friends` | Pix IDs, exact search, friend requests, friendships, and presence (from WebSocket connections) | It 2 |
| `invitations` | Creates invitations with a 30 s expiry, checks friendship and busy state, and on acceptance creates a session in `SessionRegistry` | It 2 |
| `push`, `turn` | Sends FCM messages to the device tokens; issues time-limited TURN credentials | It 2 |

### 2.3 Data models

```kotlin
// ---- Guide ----------------------------------------------------------------
data class ReferenceGuide(
    val id: String,               // UUID; the subject uses it to tell whether it already has the image
    val cutout: Bitmap,           // ARGB_8888, person only, transparent background, cropped to the person
    val outline: Bitmap,          // same size as cutout; 2–3 px light stroke
    val aspect: Float,            // cutout width / height
    val source: GuideSource,      // GALLERY or GENERATED
)
enum class GuideStyle { CUTOUT, OUTLINE }

data class GuideState(            // everything needed to place the guide, in frame coordinates
    val guideId: String? = null,  // null = no guide
    val cx: Float = 0.5f,         // guide center, 0..1 of the 3:4 portrait frame
    val cy: Float = 0.5f,
    val height: Float = 0.7f,     // guide height / frame height; 0.21..2.1 (30–300 % of the start)
    val opacity: Float = 0.5f,    // 0.1..0.9
    val style: GuideStyle = GuideStyle.OUTLINE,
    val visible: Boolean = true,
)

// ---- Camera ---------------------------------------------------------------
data class CameraCapabilities(
    val minZoom: Float, val maxZoom: Float,
    val zoomStops: List<Float>,   // chips shown to both users, e.g. [0.6, 1, 2, 3] within [min, max]
    val hasFlash: Boolean, val supportsFocus: Boolean,
)

// ---- Session --------------------------------------------------------------
enum class Role { PHOTOGRAPHER, SUBJECT }
sealed interface SessionEntry {
    data object NewRoom : SessionEntry                               // It 1, photographer asks for a code
    data class RoomCode(val code: String) : SessionEntry            // It 1
    data class Invitation(val invitationId: String) : SessionEntry  // It 2
}
sealed interface SessionState {
    data object Idle : SessionState
    data class Waiting(val entry: SessionEntry) : SessionState       // code shown or invitation sent
    data class Connecting(val sessionId: String?) : SessionState
    data class Connected(val sessionId: String, val peer: PeerInfo, val role: Role) : SessionState
    data class Reconnecting(val sessionId: String, val deadlineMs: Long) : SessionState   // It 2
    data class Ended(val reason: EndReason) : SessionState
}
data class PeerInfo(val displayName: String, val pixId: String?)
enum class EndReason { LEFT, PEER_LEFT, CONNECTION_LOST, NOT_FOUND, DECLINED, EXPIRED, CANCELLED, ERROR }

// ---- Generation -----------------------------------------------------------
data class PoseTemplate(val id: String, val label: String)   // the prompt text stays on the server
sealed interface CandidateEvent {
    val templateId: String
    data class Ready(override val templateId: String, val image: Bitmap) : CandidateEvent
    data class Failed(override val templateId: String, val error: GenerationError) : CandidateEvent
}
enum class GenerationError { OFFLINE, TIMEOUT, RATE_LIMITED, REJECTED, SERVER }
```

### 2.4 State machines

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Waiting: start (code shown or invite sent)
  Idle --> Connecting: join (code entered or invite accepted)
  Waiting --> Connecting: peer joined
  Waiting --> Ended: cancel, decline, expire
  Connecting --> Connected: ICE connected and both channels open
  Connecting --> Ended: 15 s timeout or NOT_FOUND
  Connected --> Reconnecting: ICE disconnected or network changed
  Reconnecting --> Connected: ICE restart succeeds within 10 s
  Reconnecting --> Ended: 10 s passed
  Connected --> Ended: leave or peer left
  Ended --> Idle: back to camera
```

*Figure 9. `SessionState` on each phone. In Iteration 1 there is no Reconnecting state: a failed connection goes straight to Ended (CONNECTION_LOST).*

```mermaid
stateDiagram-v2
  direction LR
  [*] --> pending: POST /invitations
  pending --> accepted: accept
  pending --> declined: decline
  pending --> cancelled: sender cancels
  pending --> expired: 30 s passed
  accepted --> [*]
  declined --> [*]
  cancelled --> [*]
  expired --> [*]
```

*Figure 10. Invitation status on the server (Iteration 2). Only `pending` can change.*

### 2.5 Protocols and APIs

#### 2.5.1 Data channel protocol (phone ↔ phone)

Two channels are opened by the photographer when it creates the offer:

- `realtime`: `ordered = false`, `maxRetransmits = 0`.
- `reliable`: ordered, reliable.

Every message uses one JSON envelope. Receivers ignore unknown types, so older builds keep working. Receivers also drop a `realtime` message whose `seq` is not newer than the last one applied for that type.

```json
{ "v": 1, "t": "guide.state", "seq": 412, "ts": 1759212345678, "b": { ...body... } }
```

| Type | Channel | Dir. | Body and behavior | When |
|----|----|----|----|----|
| `hello` | reliable | both | `protocol`, `appVersion`, `role`, `name`, `haveGuideId`. First message; a protocol mismatch ends the session with an error. | It 1 |
| `camera.capabilities` | reliable | P→S | `capabilities`: `{minZoom, maxZoom, zoomStops, hasFlash, supportsFocus}`. Sent after `hello`; the subject builds its zoom chips from it. | It 1 |
| `guide.image.begin` | reliable | P→S | `guideId`, `format` (webp), `width`, `height`, `bytes`, `chunks`. Skipped if the subject reported the same `haveGuideId`. | It 1 |
| `guide.image.chunk` | reliable | P→S | `guideId`, `index`, `data` (Base64 of ≤ 12 KiB, so each message is ≤ 16 KiB). | It 1 |
| `guide.image.end` | reliable | P→S | `guideId`, `crc32`. The subject decodes the image and derives the outline itself (2.6.1). | It 1 |
| `guide.state` | realtime / reliable | P→S | `state` (all `GuideState` fields), `final`. Sent on `realtime` at most every 50 ms during a gesture, then with `final = true` on `reliable` when the gesture ends, so the final state always arrives. | It 1 |
| `guide.clear` | reliable | P→S | No body. The guide was removed. | It 1 |
| `camera.zoom.set` | realtime | S→P | `ratio`. Applied if remote control is allowed; clamped to the supported range. | It 1 |
| `camera.state` | realtime / reliable | P→S | `zoom` (applied value), `by` (PHOTOGRAPHER or SUBJECT), `final`. The same realtime-then-final pattern as `guide.state`. | It 1 |
| `camera.shutter.request` | reliable | S→P | `requestId`, `countdown` (0 or 3). Duplicate requests during a countdown are ignored. | It 1 |
| `camera.countdown` | reliable | P→S | `requestId`, `remaining`. | It 2 |
| `camera.shutter.result` | reliable | P→S | `requestId`, `ok`, `error` (NOT_ALLOWED, SAVE_FAILED, CANCELLED). | It 1 |
| `control.permission` | reliable | P→S | `allowed`. Sent on connect and whenever the toggle changes; the subject disables its controls accordingly. | It 2 |
| `camera.focus`, `camera.exposure`, `camera.flash` | reliable | S→P | Normalized point, exposure index, flash mode. | It 3+ |
| `session.leave` | reliable | both | `reason`. Sent before closing so the other phone can show "left" instead of "connection lost". | It 1 |
| `ping` / `pong` | realtime | both | `ts`. Every 2 s; used to log round-trip time for NFR measurement. | It 1 |

#### 2.5.2 Signaling protocol (phone ↔ server, WebSocket)

JSON text frames over `wss://<host>/ws`, each with a `type` field, for example `{"type": "room.join", "code": "482915"}`. Unknown types get `{"type": "error", "code": "UNKNOWN_TYPE"}`. From Iteration 2 the access token is sent in the first message. The photographer always sends the offer.

| Client → server | Meaning | Server → client | When |
|----|----|----|----|
| `room.create {}` | Photographer starts a room-code session | `room.created {code, sessionId, iceServers}` | It 1 |
| `room.join {code}` | Subject joins by code | `session.joined {sessionId, role, peer}` or `error {NOT_FOUND \| FULL \| EXPIRED}`; the photographer gets `peer.joined {peer}` | It 1 |
| `signal {sdp \| candidate}` | Offer, answer, or ICE candidate for the other peer | `signal {...}` relayed unchanged | It 1 |
| `leave {}` | Leaves the session | `peer.left {reason}` to the other peer | It 1 |
| `auth {token}` | First message after connecting; marks the user online | `auth.ok`; then `invitation.accepted {invitationId, sessionId}` and similar events | It 2 |
| `session.join {sessionId}` | Both phones join after an invitation is accepted, and again when reconnecting | `session.joined`, `peer.joined` as above | It 2 |

Room codes are 6 random digits, unique among active rooms, and expire after 10 minutes without a subject (FR-8.4). A session is removed when the photographer leaves, or 60 s after its last peer disconnects.

#### 2.5.3 REST API (phone ↔ server)

Base path `/api/v1`, JSON over HTTPS. From Iteration 2, requests carry `Authorization: Bearer <token>`. Errors use one shape: `{"error": {"code": "PIX_ID_TAKEN", "message": "..."}}`.

| Endpoint | Request → response | Errors | When |
|----|----|----|----|
| `GET /pose-templates` | → `[{id, label}]`. Lets the server change templates without an app update. | — | It 1 |
| `POST /poses` | Multipart: `image` (JPEG, long side ≤ 1024 px), `templateId`, `seed`, optional `description` (It 2) → `{templateId, image: Base64 JPEG, elapsedMs}`. The app sends 4 of these in parallel. | `400 INVALID_IMAGE`, `400 UNKNOWN_TEMPLATE`, `422 REJECTED`, `429 RATE_LIMITED`, `502 UPSTREAM_ERROR`, `504 UPSTREAM_TIMEOUT` (25 s) | It 1 |
| `POST /auth/google` | `{idToken}` → `{accessToken, user: {id, pixId?, displayName}}` | `401 INVALID_TOKEN` | It 2 |
| `PUT /me/pix-id` | `{pixId}` → `{user}` | `409 PIX_ID_TAKEN`, `422 INVALID_PIX_ID` | It 2 |
| `PUT /me/device` | `{fcmToken}` → 204 | — | It 2 |
| `GET /users/by-pix-id/{pixId}` | → `{userId, pixId, displayName, relation: none \| friend \| requested \| self}`. Exact match only. | `404 NOT_FOUND` | It 2 |
| `POST /friend-requests` | `{toUserId}` → `201 {requestId}`; the receiver is notified by FCM | `409 ALREADY_FRIENDS`, `409 ALREADY_REQUESTED` | It 2 |
| `GET /friend-requests?box=incoming` | → `[{requestId, from, createdAt}]` | — | It 2 |
| `POST /friend-requests/{id}/accept`, `/decline` | → 204 | `404`, `409 NOT_PENDING` | It 2 |
| `GET /friends`, `DELETE /friends/{userId}` | → `[{userId, pixId, displayName, online}]`; delete → 204 | — | It 2 |
| `POST /invitations` | `{toUserId, allowRemoteControl}` → `201 {invitationId, expiresAt}` | `403 NOT_FRIENDS`, `409 PEER_BUSY` | It 2 |
| `POST /invitations/{id}/accept` | → `{sessionId, iceServers, allowRemoteControl}` | `410 EXPIRED`, `410 CANCELLED` | It 2 |
| `POST /invitations/{id}/decline`, `/cancel` | → 204; the other side is told over WebSocket | `409 NOT_PENDING` | It 2 |
| `GET /ice-servers` | → `{iceServers: [{urls, username, credential}], ttlSec}`; STUN and TURN with credentials valid for 1 hour | — | It 2 |

### 2.6 Algorithms and AI components

#### 2.6.1 Reference guide: segmentation and outline

1.  **Load.** Decode the picked image, applying its EXIF rotation, and downscale so the long side is 1280 px.
2.  **Segment.** Run the ML Kit subject segmenter with the foreground bitmap and the foreground confidence mask enabled. The segmenter's model is delivered by Google Play services, so the first use checks that the module is installed and waits for its download.
3.  **Check for a person.** If fewer than 2% of the pixels have confidence ≥ 0.5, the step fails with `NoPersonFound` (FR-2.4). All detected subjects are kept (FR-2.5).
4.  **Cutout.** Use the foreground bitmap and crop it to the bounding box of the mask (confidence ≥ 0.5) plus a 2% margin. Store the result's aspect ratio.
5.  **Outline.** Threshold the mask at 0.5. A foreground pixel with at least one background pixel among its 8 neighbors becomes an edge. Dilate the edges to a 2–3 px stroke (scaled to the output size) and draw them in a light color on a transparent bitmap of the cutout size.
6.  **Hand over.** Put the `ReferenceGuide` into `GuideRepository`. The subject receives only the cutout (WebP with alpha, height ≤ 720 px) and runs step 5 on its alpha channel, which halves the data sent.

All steps run on `Dispatchers.Default`. Target: ≤ 2 s from selection to *Reference confirm* (NFR-3).

#### 2.6.2 Guide geometry (shared coordinates)

All phones use the same 3:4 portrait frame (AD-12). CameraX binds Preview, ImageCapture, and ImageAnalysis in one `UseCaseGroup` with a 3:4 `ViewPort`, so the preview, the saved photo, and the streamed frame cover the same field of view. Each phone shows the whole frame, fitted and centered:

```text
frame  W × H   (e.g. 720 × 960)          view  w × h   (the preview or the remote video area on screen)
scale  s  = min(w / W, h / H)            offset  ox = (w − W·s) / 2,   oy = (h − H·s) / 2

frame → view:   x = ox + cx · W · s          y = oy + cy · H · s
view  → frame:  cx = (x − ox) / (W · s)      cy = (y − oy) / (H · s)
guide size on screen:   hPx = height · H · s,   wPx = hPx · aspect
```

**Gestures.** The photographer's pan and zoom deltas are converted with *view → frame* and applied to `GuideState`. `height` is limited to 0.21–2.1, and `cx`, `cy` are limited so that at least 20% of the guide's width and height stay inside the frame (FR-3.2, FR-3.3). Because only frame coordinates are sent, the subject's phone places the guide on the same part of the image regardless of its screen size (FR-3.7, NFR-8).

#### 2.6.3 Pose generation

1.  **Scene photo.** Take the latest analysis frame (or a still from ImageCapture), rotate it to portrait, resize so the long side is 1024 px, and encode it as JPEG (quality 85). Location and other metadata are removed.
2.  **Requests.** Send one `POST /poses` per template (4 in parallel), each with a new random `seed`. *Try other poses* repeats the same templates with new seeds.
3.  **Server prompt.** Each template holds a pose description. The server wraps it in a fixed prompt: *"Keep the same person (face, hair, clothing), the same background, camera angle, and lighting. Change only the person's pose to: {pose}. Full body, photorealistic."* In Iteration 2 the user's description (FR-4.8) replaces `{pose}` after a length check (≤ 100 characters).
4.  **Progressive results.** The app maps each response to a `CandidateEvent`. The screen fills its slots as events arrive and moves to *Pick a pose* when all are done, or at 30 s if at least one is ready. Zero candidates means *Couldn't create poses* (FR-4.7).
5.  **Cancellation.** *Cancel* cancels the coroutine scope, which cancels the HTTP calls. The server also stops waiting for the upstream API after 25 s.

**API selection criteria** (the result and rationale are recorded here after the backend task):

- identity and background preservation, judged on 10 test scenes
- latency (median ≤ 15 s)
- cost per image and free quota
- rate limits
- support for Korean prompts
- content policy for photos of people

#### 2.6.4 Video pipeline

- **Capture.** `ImageAnalysis` runs at 960×720 in YUV_420_888 with `STRATEGY_KEEP_ONLY_LATEST` on a dedicated single-thread executor. While streaming, `CameraFrameSource` copies each frame into a WebRTC I420 buffer with the rotation, passes it to the video source, and closes the `ImageProxy` immediately.
- **Encoding.** Hardware H.264 is preferred, with VP8 as the fallback. The target is 720×960 at 30 fps and a maximum bitrate of 2.5 Mbps (NFR-12). The degradation preference is *maintain framerate*, so poor networks lower resolution before frame rate (NFR-6).
- **Rendering.** The subject renders the remote track in a `SurfaceViewRenderer` with aspect-fit scaling. The guide is drawn by `GuideOverlayView`, a custom View on top that uses the same fitted rectangle (2.6.2).
- **Later optimization.** If CPU use or battery use misses NFR-12, switch to a GPU path: a CameraX Preview surface backed by WebRTC's `SurfaceTextureHelper` avoids the YUV copy.

#### 2.6.5 Remote control

- **Zoom.** The subject's chip selection is shown immediately (optimistic) and sent as `camera.zoom.set`. The photographer clamps the value, calls `CameraControl.setZoomRatio`, and echoes `camera.state`, and the subject then snaps to the echoed value. The zoom stops come from the camera's `ZoomState` range: 0.6 only if `minZoom` is below 1, and 2 and 3 only if they are within `maxZoom`.
- **Shutter.** Figure 4 shows the flow. `RemoteControlHandler` checks the permission and runs the countdown in the photographer's session scope. A disconnect or `session.leave` cancels the countdown, and the result is `CANCELLED`.
- **Notices.** The photographer's UI shows a toast for each applied remote action, using the `by` field (FR-7.4).

#### 2.6.6 Reconnection (It 2)

When the ICE state becomes *disconnected*, or Android reports a network change, `RtcSessionManager` enters Reconnecting with a 10 s deadline:

1.  It reconnects the WebSocket with `session.join`, calls `restartIce()`, and the photographer sends a new offer.
2.  On success, `hello` is exchanged again and the photographer resends `camera.capabilities` and `guide.state`. It resends the image only if `haveGuideId` differs.
3.  If the deadline passes, the session ends with `CONNECTION_LOST`. The subject's *Reconnect* button retries `session.join` while the server still holds the session.

### 2.7 Database (It 2)

Iteration 1 has no database: the server keeps rooms in memory. Iteration 2 adds the following schema. Sessions, room codes, and online presence stay in memory because they are short-lived.

```mermaid
erDiagram
  USERS ||--o{ DEVICES : registers
  USERS ||--o{ FRIEND_REQUESTS : "sends or receives"
  USERS ||--o{ FRIENDSHIPS : "is part of"
  USERS ||--o{ INVITATIONS : "sends or receives"
  USERS {
    uuid id PK
    string google_sub UK
    string pix_id UK
    string display_name
    timestamp created_at
  }
  DEVICES {
    uuid id PK
    uuid user_id FK
    string fcm_token UK
    timestamp updated_at
  }
  FRIEND_REQUESTS {
    uuid id PK
    uuid from_user_id FK
    uuid to_user_id FK
    string status
    timestamp created_at
    timestamp responded_at
  }
  FRIENDSHIPS {
    uuid user_low_id PK, FK
    uuid user_high_id PK, FK
    timestamp created_at
  }
  INVITATIONS {
    uuid id PK
    uuid from_user_id FK
    uuid to_user_id FK
    string status
    boolean allow_remote_control
    uuid session_id
    timestamp created_at
    timestamp expires_at
  }
```

*Figure 11. Iteration 2 database schema*

| Table | Rules |
|----|----|
| `users` | `pix_id` matches `^[a-z0-9._]{4,20}$` and is unique; it may be null until the user chooses one. `google_sub` links the account to the Google identity. |
| `devices` | One row per FCM token; the token is updated on `onNewToken`. Tokens that FCM reports as invalid are deleted. |
| `friend_requests` | `status` is pending, accepted, or declined. At most one `pending` request per pair, enforced by a partial unique index on (from, to) where status = pending. Accepting it inserts a friendship in the same transaction. |
| `friendships` | One row per pair, stored with the smaller user ID first (`user_low_id < user_high_id`) so the pair cannot appear twice. Removing a friend deletes the row. |
| `invitations` | `status` follows Figure 10. `expires_at = created_at + 30 s`. A pending invitation past its expiry is treated as expired when read, and a periodic job marks it. `session_id` is set on acceptance. |

### 2.8 Implementation decisions

| Topic | Decision |
|----|----|
| **UI structure** | One activity with a Navigation graph; each wireframe screen is one destination. Each screen's ViewModel exposes a single UI state (`StateFlow`) and receives user events. Modules are created in one place, so a fake can stand in for a module that is not ready yet. |
| **Concurrency** | Segmentation, outline, and image encoding run on `Dispatchers.Default`; network and file work on `Dispatchers.IO`. CameraX analysis uses its own single-thread executor. All WebRTC and WebSocket callbacks hop onto one serial session scope (`limitedParallelism(1)`), so session state changes never race. WebRTC's own threads are never blocked. |
| **Message rate** | `guide.state` and `camera.state` are throttled to 20 Hz during gestures, and the final value goes on the reliable channel (2.5.1). Receivers drop stale `seq`. |
| **Backpressure** | Image chunks are sent only while the reliable channel's `bufferedAmount` is below 256 KiB, so large transfers never delay control messages. |
| **Caching** | The current guide and the last candidate set are kept in memory for the app process only; no gallery or generated images are written to disk. The template list is cached in memory after the first call. The subject keeps the last received guide image by `guideId`, so a reconnect does not resend it. |
| **Lifecycle** | The camera binds to the lifecycle of the camera screen; ViewModels keep UI state across rotation. If the photographer's app goes to the background, the camera is released and the video pauses. The session stays open for 60 s, and the subject sees that the camera is paused. No foreground service is used in Iteration 1. |
| **Error handling** | Module interfaces return `Result` with typed errors (`NoPersonFound`, `GenerationError`, `EndReason`). ViewModels map them to the failure screens in the wireframe, and each maps to exactly one screen. |
| **Timeouts** | Pose request: 30 s on the client, 25 s from server to API. Session connecting: 15 s. Reconnect window: 10 s. Invitation: 30 s. Room code: 10 min. |
| **Configuration and secrets** | The server URL is set per build type in `BuildConfig`. The API key, JWT secret, and TURN secret are server environment variables and are never committed; `.env.example` lists their names. |
| **Privacy** | The server does not log request bodies or images, and discards scene photos after responding (NFR-13). `POST /poses` is rate-limited per device or user, for example 20 per hour, to control cost. |
| **Measurement hooks** | `Timings` logs named timestamps with a shared tag, so NFR latencies can be read from logcat without extra tools. Examples: `seg.start`/`seg.end`, `pose.first`, `guide.sent`/`guide.applied`, and `rtt` from ping. |
| **SDK vs in-house** | **Use SDKs** for segmentation (ML Kit), real-time media (WebRTC), push (FCM), and sign-in (Google). These are hard problems with mature solutions. **Build in-house** the parts that make Pix different: guide geometry and sync, the message protocol, remote control, and the pose prompt pipeline. |

### 2.9 Module ownership and build order

| Module | Owner (role) | Iteration 1 | Iteration 2 | Provides to |
|----|----|----|----|----|
| **App shell and navigation** | Camera/Overlay | Activity, navigation graph, permission flow, `AppContainer` | Account screens | All screens |
| **Camera** | Camera/Overlay | Preview, capture to MediaStore, zoom, 3:4 viewport, `setFrameSink` | Focus and exposure | Session, remote control |
| **Guide overlay** | Camera/Overlay | `GuideRepository`, `GuideGeometry`, overlay gestures, opacity, style | Hide, replace | Guide sync, Subject view |
| **Reference guide** | PM | Picker, segmentation, cutout, outline, *No person found* | Multi-person polish | Guide overlay |
| **Pose generation** | Server/AI/Sync | API choice, `POST /poses`, templates, `PoseGenerator` | Described poses | Reference guide |
| **Server and signaling** | Server/AI/Sync | WebSocket hub, room codes, deployment on the test network | Auth, friends, invitations, DB, FCM, TURN | Session |
| **Real-time session** | Real-time | `SignalingClient`, `PeerConnectionClient`, `CameraFrameSource`, codec, router | ICE restart, TURN | Guide sync, remote control |
| **Guide sync and remote control** | Server/AI/Sync | `GuideSyncer`, `RemoteControlHandler` (zoom, shutter), Subject view state | Permission, countdown | UI |
| **Accounts and friends** | **TBD** | — | Repositories, push service, screens | Invitations |

**Shared contracts in code.** `android/` holds the Gradle project, which builds an empty app, and the contract files marked \* in 2.1.

- The contracts are the module interfaces (2.1), data models (2.3), data channel and signaling messages (2.5.1, 2.5.2), and the REST API (2.5.3).
- Everything else is built by the owners in their tasks: screens, implementations, fakes, and the server.
- A contract changes only through a pull request that the affected owners review, together with this document.

**Iteration 1 build order** (follows the task schedule):

1.  **By 10/2.** The app shell with a working camera, fakes for the module interfaces in 2.1, and the server skeleton with `room.*` and `/poses` stubs.
2.  **By 10/3–10/5.** These three can proceed in parallel against the fakes:
    - reference guide (segmentation) and guide overlay
    - pose generation against the real API
    - peer connection with video on the same Wi-Fi
3.  **By 10/6–10/7.** Replace the fakes: the real session carries `guide.*` and `camera.*` messages, and remote zoom and shutter work end to end.
4.  **By 10/8.** Integration on two test phones, then latency measurement with the `Timings` logs.

### 2.10 Repository and branches

```text
swpp-2026-project-team-10/
├─ android/        Android app (Gradle project with the shared contracts; open this folder in Android Studio)
├─ server/         FastAPI app (created in the backend server task); .env.example for secrets
├─ docs/images/    images used by the wiki if needed
└─ .github/        issue and pull-request templates, CI workflow
```

- **main**: stable; updated from **dev** with a merge commit at the end of each iteration. `iteration-N-demo` is created from main for the demo.
- **dev**: integration branch. Each task gets its own branch from dev (for example `feat/12-guide-overlay`, with the issue number) and returns through a pull request that is **squash-merged**, so dev has one commit per task.
- **Commit messages and PR titles** follow [Conventional Commits](https://www.conventionalcommits.org) (for example `feat: add guide overlay`), and branch names start with the same type.

## 3. Design Patterns (Iteration 5)

To be written in Iteration 5, with at least two patterns documented in detail. Each will list its location, the problem it solves, why it was chosen, its benefit, a short snippet, and the component roles. These are the candidates that the current design already uses:

| Pattern | Where | Problem it addresses |
|----|----|----|
| **State** | `SessionState`, `RtcSessionManager` | Different allowed actions and UI in each connection phase (Figure 9) |
| **Observer** | `StateFlow` in repositories and ViewModels | Many screens and the syncer react to one guide or session state |
| **Adapter** | `CameraFrameSource`; server `ImageEditProvider` adapters | CameraX frames to the WebRTC video source; one interface over different image APIs |
| **Strategy** | `SessionEntry` (room code or invitation); guide style renderers | Switch how a session starts, or how the guide is drawn, without changing callers |
| **Command** | `camera.*` messages handled by `RemoteControlHandler` | Remote actions as objects that can be validated, queued, cancelled, and logged |
| **Repository / Facade** | `GuideRepository`, `SessionManager` | A simple interface over CameraX, ML Kit, WebRTC, and the network, which also makes fakes possible |
