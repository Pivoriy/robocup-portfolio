# AI & HMI Projects — RoboCup 2027

Three ROS 2 Jazzy modules developed for RoboCup 2027: RGB-D object localization and grasp generation, VLM task planning, and voice I/O.

---

## 1. Perception

Finds objects from text queries in RGB-D streams, segments them with SAM 2.1, and generates ranked top-down grasps for a parallel-jaw gripper. Runs as a ROS 2 Action server and a PySide6 desktop tool.

Object segmentation and projected grasp candidate:

![Soup can segmentation and projected grasp candidate](images/perception-2d.png)

Masked 3D point cloud and target gripper TCP pose:

![Soup can point cloud and grasp candidate](images/perception-3d.png)

### What It Does
- **Grasp pipeline:** takes a synchronized RGB-D frame and an object description such as `"the blue cap tube"`, queries a VLM over HTTP for a 2D target point, segments the object with SAM 2.1, reconstructs the 3D point cloud from depth, estimates the table surface below it, and samples collision-checked top-down grasps for a WSG 50-110 gripper.
- **Motion checks & timestamps:** verifies that the arm and base are stationary across depth frames and resolves transforms at the image capture timestamp.
- **ROS 2 interface:** `/perception/detect_grasps` takes an object description and target frame, and returns ranked grasp candidates with TCP pose, pre-grasp approach pose, finger opening width, and quality score. Debug markers publish on `/perception/markers`.
- **Desktop GUI:** loads RGB-D files or ROS snapshots, lets you refine segmentation points and masks manually, displays the 3D point cloud and gripper geometry, and exports masks and JSON results.

---

## 2. VLM Task Planning, Verification & Recovery

VLM node for task planning, condition checks, and failure recovery over ROS 2, with a MuJoCo and PySide6 desktop simulator.

![Workstation cleaning in the MuJoCo healthcare task planner](images/vlm-sim.png)

### What It Does
- **VLM client:** sends JSON-Schema requests over HTTP to an OpenAI-compatible remote API or local inference server, validating responses against strict schemas.
- **Task planning:** `/vlm/plan_task` takes a task prompt, allowed skills and arguments, known locations, and current state, then builds a step graph with success and failure branches, a short status summary, or a clarification question when the request is ambiguous.
- **Condition verification:** `/vlm/verify` checks named conditions against text context or a fresh camera frame and returns met, not met, or unknown for each condition.
- **Failure recovery:** `/vlm/recover` takes a failed step, error source and code, and current state, then decides between retrying bounded steps, replanning, asking a human for physical assistance, or aborting the mission.
- **Safety & validation:** rejects unknown skills or unallowed arguments, blocks recovery immediately when fault or unconfirmed-stop flags are active, and rejects overlapping requests when busy.
- **Simulator & testing:** includes a PySide6 and MuJoCo clinic simulator displaying the behavior graph, 3D scene, and camera feed without ROS, plus a deterministic mock mode for automated tests.

---

## 3. HMI

Voice I/O module that lets the robot speak instructions, listen for responses, handle interruptions, and detect wake or stop words.

### What It Does
- **Speech pipeline:** runs Silero VAD for speech detection, `sherpa-onnx` Parakeet TDT for speech-to-text, and `kokoro-onnx` for streaming text-to-speech on CPU, with startup model warmup.
- **ROS 2 actions:** `/hmi/speak` synthesizes and plays speech with interruption detection; `/hmi/listen` waits for speech and transcribes it with hotword biasing and timeouts; `/hmi/interact` combines Speak and Listen into a single turn.
- **Listening modes & topics:** `/hmi/set_mode` switches background listening between off, stop-only, wake-word, and open-dialog modes. Background transcripts with wake and stop flags publish on `/hmi/utterances`, device telemetry on `/hmi/audio_status`, and captions on `/hmi/subtitles`.
- **Concurrency & echo handling:** speaking and listening use separate locks, allowing short replies while background listening stays active. The microphone mutes automatically during playback or stays open on microphone arrays with hardware echo cancellation for mid-sentence barge-in.
- **Testing & CLI:** supports live audio hardware, virtual audio playback over WAV or PCM streams through the ONNX pipeline, text injection for automated tests, and a CLI tool for microphone and speaker checks.

---

*The two Perception screenshots use RGB-D sample data from [GraspNet-1Billion](https://graspnet.net/datasets), © GraspNet team, MVIG, Shanghai Jiao Tong University, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).*
