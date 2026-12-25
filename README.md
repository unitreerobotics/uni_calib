<div align="center">
  <h1 align="center"> UNICALIB </h1>
  <h3 align="center"> Unitree Robotics </h3>
  <p align="center">
    <a> English </a> | <a href="README_zh-CN.md">中文</a>
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/version-0.3.0-blue?style=flat" alt="version">
    <img src="https://img.shields.io/badge/platform-Linux%20x86__64-lightgrey?style=flat&logo=linux&logoColor=white" alt="platform">
  </p>
</div>

## 1、 📖 Introduction

UNICALIB is a camera calibration workbench for Unitree robots. Everything runs in the browser: move the board as the on-screen prompts direct, and UNICALIB picks the images, runs the calibration and gives an accept/reject verdict. Results can be copied to the robot with one click.

* **Intrinsic calibration**: left wrist / right wrist / head left / head right camera, or any custom image folder
* **Extrinsic calibration**: head stereo pair, or custom multi-camera data
* **Hand-eye calibration**:
  * **Eye-in-hand**: left / right arm wrist camera, board fixed
  * **Eye-to-hand**: head camera (stereo or mono), board held in the hand (one board in each hand)
  * Both support live capture from the robot and custom data
* **Focus check**: before calibrating, live guidance while you turn the lens focus ring by hand — which way to turn and when to stop
* **Board parameter check**: during capture, the entered square counts are checked against the real board in the image (for ChArUco, the ArUco dictionary too)
* **Camera models**: **Pinhole** (FOV ≤ 120°, OpenCV k1, k2, p1, p2, k3) and **Fisheye KB** (FOV > 120°, Kannala-Brandt KB4, same as OpenCV `cv2.fisheye`)
* **Boards**: **plain chessboard** or **ChArUco board**; both can be generated on the page as 1:1 PDF files
* Automatic acceptance checks, a results panel, a hand-eye **3D view**, and one-click **copy to robot**
* Interface in **中文 / English**

### 🆕 New in v0.3.0

* **G1+ support** for hand-eye calibration (eye-in-hand and eye-to-hand), including its 2-DoF head — see the robot table below
* **Autonomous capture** for hand-eye calibration: the robot drives the arm through a sequence of poses by itself and captures each group automatically, so you no longer have to position the arm and click **Capture** for every group (eye-in-hand and eye-to-hand)
* **Tutorial videos** for hand-eye calibration: [eye-in-hand (English)](docs/Video/eyeinhand_en.mp4) · [中文](docs/Video/eyeinhand_zh.mp4), [eye-to-hand (English)](docs/Video/eyetohand_en.mp4) · [中文](docs/Video/eyetohand_zh.mp4)

Robots supported for hand-eye calibration ("Live from robot"):

| Robot | URDF (in this repo's `urdf/`) | Eye-in-hand: kinematic chain (included in forward kinematics) | Eye-to-hand: link carrying the head camera | Notes |
|---|---|---|---|---|
| G1_D | `g1_d_description/g1_d.urdf` | `AGV_link` → lift → waist pitch → waist yaw → arm | `head_link` (fixed head) | Wheeled base; do not move the base |
| G1 (29 DoF) | `g1_description/g1_29dof_rev_1_0.urdf` | `pelvis` → waist yaw / roll / pitch → arm | `head_link` (fixed head) | Torso must be fixed (hung or propped); waist-locked versions not supported yet |
| G1+ | `g1_pl_description/g1_pl.urdf` | `pelvis` → waist yaw / roll / pitch → arm | `head_link` (2-DoF head: neck pitch / yaw) | Bipedal; torso must be fixed (hung or propped) |
| R1-A7-D | `r1_d_description/r1_d_with_dex1_1.urdf` | `base_link` → lift → waist yaw → arm | `head_yaw_Link` (head pitch / yaw) | Enters zero-torque mode at the start |
| H2-D | `h2_d_description/h2d.urdf` | `base_link` → waist pitch → arm (lift taken as 0) | `head_yaw_link` (head pitch / yaw) | The lift must not move during capture; the motion-control service does not need to be released |

* For eye-to-hand, the lift and waist cancel out in the relative forward kinematics "head link → wrist link", so they may move during capture
* The hold gains of R1-A7-D and H2-D have been verified on real robots in eye-to-hand capture; the head motor indices and directions of R1-A7-D have not been checked separately yet. Eye-to-hand on G1 has not been verified on a real robot yet

Robots that cannot use "Live from robot" for hand-eye calibration can use "Custom data" instead, see Section 9.5.

---

## 2、 ⚙️ Installation & Launch

### 2.1 Package contents

```
uni_clib/
├─ UNICALIB-0.3.0-x86_64.AppImage          the calibration workbench (single file, no installation)
├─ UNICALIB-0.3.0-x86_64.AppImage.sha256   checksum
├─ urdf/                                   URDFs + meshes for hand-eye calibration (G1 / G1+ / G1_D / R1-A7-D / H2-D), see urdf/README.md
├─ docs/images/                            images used in this document (en/ = English UI versions)
├─ docs/Video/                             hand-eye calibration tutorial videos (eye-in-hand / eye-to-hand, 中文 / English)
├─ README.md                               English documentation (this file)
└─ README_zh-CN.md                         Chinese documentation
```

### 2.2 Launch

```bash
sudo apt install git-lfs
git lfs install
git clone https://github.com/unitreerobotics/uni_calib.git
cd uni_calib
git lfs pull
sha256sum -c UNICALIB-0.3.0-x86_64.AppImage.sha256   # optional: verify the download
chmod +x UNICALIB-0.3.0-x86_64.AppImage
./UNICALIB-0.3.0-x86_64.AppImage    # or double-click the AppImage
```

To get a specific version:

```bash
sudo apt install git-lfs
git lfs install
git clone https://github.com/unitreerobotics/uni_calib.git
cd uni_calib
git fetch --tags
git checkout v0.3.0
git lfs pull

chmod +x UNICALIB-0.3.0-x86_64.AppImage
./UNICALIB-0.3.0-x86_64.AppImage    # or double-click the AppImage
```

### 2.3 Requirements

* x86_64 Linux, glibc ≥ 2.35 (Ubuntu 22.04 or later)
* No Python or other dependencies to install (the `unitree_sdk2py` and cyclonedds needed for hand-eye calibration are bundled)
* For live capture, the TeleImager image service must be running on the robot, see Section 3

### 2.4 Quit

Press `Ctrl+C` in the terminal, or close all pages and the program exits a few seconds later.

---

## 3、 🤖 Robot-side Preparation (required when calibrating with the robot)

UNICALIB does not run on the robot; it reads the robot's camera images over the network from your PC.
Therefore **the [TeleImager](https://github.com/unitreerobotics/teleimager) image service must be installed and running on the robot**.

This step is not needed when calibrating existing images with "Custom data".

### 3.1 TeleImager

UNICALIB requests the camera config from the config port (default 60000), then subscribes to each camera's JPEG stream on the port given in that config.

Install, configure (camera names, ports, resolution, …) and start TeleImager on the robot as described in its [documentation](https://github.com/unitreerobotics/teleimager).

Camera names: head stereo `head_camera` (or `head_stereo_camera`, side-by-side, `binocular: true`);
wrists `left_wrist_camera` / `right_wrist_camera` (or `wrist_left_camera` / `wrist_right_camera`). Both naming schemes are recognized.

### 3.2 Network and login

* Your PC and the robot are on the same network and the robot's IP is reachable (default `192.168.123.164`)
* SSH is enabled on the robot: UNICALIB uses it to read the robot ID and other information, and to write calibration results to `/home/unitree/calib/` on the robot
* For hand-eye calibration, joint angles are read and the arms are held **over DDS directly from your PC**; nothing extra has to be installed or run on the robot.
  Your PC must therefore be on the robot's DDS network (e.g. the `192.168.123.x` subnet). **A wired connection is recommended** (hold commands are sent at 250 Hz, and Wi-Fi packet loss degrades the hold)

### 3.3 Check the connection

1. Make sure the TeleImager service is running on the robot (see the [TeleImager](https://github.com/unitreerobotics/teleimager) documentation)
2. In UNICALIB, fill in the robot IP and config port under "Robot image service" on the left (default `192.168.123.164` / `60000`)
3. Click **Detect robot & cameras**. The first time, you are asked for the robot's SSH username and password (kept only in program memory and cleared on exit). On success, the robot ID and each camera with its actual resolution and frame rate are shown

---

## 4、 🎯 Calibration Board & Capture Poses (important)

How accurate the calibration is **depends mainly on the captured images**: however small the reprojection error, the result is still unreliable if the poses are all alike or the image corners and edges are never covered.
During live capture the program checks every item and prompts you; with custom data, follow this section yourself when capturing.

### 4.1 Principles

| Requirement | Reason |
|---|---|
| **Cover all four corners and four edges**, with the board pushed right up to the image borders | Distortion grows from the center outward, and only board corners near the borders constrain it; regions never covered are a guess |
| **Tilt both left/right and up/down**, never more than 45° | Focal length and principal point can only be recovered from foreshortening; if every image faces the camera, the focal length is poorly determined. Too much tilt degrades corner localization |
| **Every pose different** | Images that only translate add no new information; 20 distinct images beat 100 similar ones |
| Board **over 50% of the image** | More corners spread over a wider area give stronger constraints |
| Board **flat, glare-free, and held still** when captured | Bending, glare and blur shift the detected corners, and those errors go straight into the result |
| **Focus first, then leave it alone** | Turning the focus ring changes focal length and distortion; focus with the "Focus check" task (Section 4.8), and recalibrate the intrinsics after refocusing |

### 4.2 Prepare the board

* In the settings on the left (Section 6), choose the board type and fill in the square counts and square size, then click **Download board** to get a 1:1 PDF; print it at "Actual size / 100%"
* After printing, **measure the square size with a ruler** and enter the measured value
* Mount it on something **rigid and flat**, printed on **matte** paper; leave a **white margin at least one square wide**; use even lighting and avoid strong light and shadows; do not change focus or resolution while capturing
* For extrinsics with a plain chessboard, the horizontal and vertical square counts must differ (e.g. 9×12); ChArUco has no such requirement

**Plain chessboard or ChArUco?**

| | Plain chessboard (default) | ChArUco board |
|---|---|---|
| Occlusion / out of frame | Not allowed; the whole board must be visible | Allowed (intrinsics / extrinsics / hand-eye): ≥ 30% and ≥ 8 corners detected in each view |
| Detection distance | Detected even when fairly far away | Each square needs about **35 px or more** in the image |
| Best for | General use | Fisheye image edges, a small stereo overlap, or a board that is hard to fit fully in the frame |

* With ChArUco, the **ArUco dictionary** and **Marker ratio** (default 0.7) on the page must match the printed board; **printing the PDF from "Download board" is recommended**

### 4.3 How to hold the board

![How to hold the board](docs/images/en/14_pose_hold_v3.png)

* **Hold the board only by the white margins on both sides**, with your fingers off the squares (with a plain chessboard, a single covered corner means the whole image is not detected)
* **Hold still for about 0.5 s at each new position**; the program saves automatically once the board is still (the prompt turns green), then move on to the next position
* The camera is fixed and you move the board; when you face the camera, tick **Mirror view** so that left and right in the image match your own
* Keep the distance close to the real working distance, with some near/far variation: too far and the corners get tiny, too close and the board blurs or leaves the frame

### 4.4 Intrinsics: which poses to capture

**① Nine positions**: the center, facing the camera; at the four corners and four edges, **push the board right up to the image border** while it still fills over 50% of the image. At least 2 images per position (change the tilt for the second one).

**At a corner, bring the side nearest the image corner closer to the camera** (top-left / top-right: top edge closer; bottom-left / bottom-right: bottom edge closer; left and right edges: the side nearest the border closer), so that the board's outer corner reaches the image corner. Tilted the other way, the image corner is left partly uncovered.

![Nine positions](docs/images/en/11_pose_positions_v4.png)

**② Tilt**: **both** left/right and up/down tilt are needed, mostly 20°–35° and never more than 45°. In-plane rotation is only a supplement and **cannot replace** tilt.

![Tilt](docs/images/en/12_pose_tilt_v3.png)

**③ Size**: the board should fill **over 50%** of every image, and at least 2 images should have it nearly fill the frame (≥ 55%) with a slight tilt; a plain chessboard must be **fully** inside the image.

![Size](docs/images/en/13_pose_size_v3.png)

#### When the program considers the capture complete (live capture)

Once every row below is satisfied and the total is reached, the program ends the capture and calibrates automatically:

| Item | Requirement | Count |
|---|---|---|
| Center, facing | Board in the image center, tilt < 15° | 2 |
| Corners | ≥ 3 board corners inside the image corner (within 25% of both borders); no tilt required, but the two images of a corner must differ in pose | 2 per corner, 8 total |
| Edges | ≥ 3 board corners near that border (within 18% of it, middle section), facing or tilted | 2 per edge, 8 total |
| Fill the frame | Board ≥ 55% of the image, tilt ≥ 10° | 2 |
| Left/right and up/down tilt | Tilt about the vertical / horizontal axis ≥ 20° | ≥ 4 each |
| Total | | ≥ 20 (max 40) |

Corners and edges are counted by **where the board corners actually fall**, not by the board's center or size; one image counts for every zone it reaches, and a diagonal tilt (≥ 20° in both directions) counts for both tilt items.

An image is **not saved** (the prompt shows why) when the board is incomplete, fills < 12% of the image, is tilted > 50°, is still moving, has glare, is blurred, or is nearly identical to a saved image.

* **Stillness**: judged from how fast the corners move; slight hand shake or an occasional jittery detection does not matter, but a board that is slowly sliding is not saved
* **Blur**: measured as the transition width of the board's black/white edges (horizontal and vertical edges separately); it is independent of board distance and also catches motion blur in a single direction
* **Glare**: only edges where the black squares are washed out too and the contrast drops clearly are counted; white squares that are merely bright (overexposed) while the black squares stay clear are not glare
* For stereo extrinsics, an image is saved only when both the left and right views are sharp and glare-free

#### Recommended order

First bring the board to a distance where it fills over 50% of the image, roughly keep that distance throughout, and work mainly with translation and tilt:

1. **Center**: facing the camera, hold still, 2 images
2. **Four corners**: top-left → top-right → bottom-right → bottom-left, with two board edges against the image borders and **the side nearest the corner tilted 20°–35° towards the camera**; 2 images per corner (this also completes the up/down tilt)
3. **Left and right edges**: board at the middle of the edge, the side nearest that edge tilted 20°–35° towards the camera; 2 images each (this also completes the left/right tilt)
4. **Top and bottom edges**: board at the middle of the edge, 2 images each
5. **Fill the frame**: bring the board closer until it almost fills the image, slightly tilted, 2 images
6. **Fill the gaps**: see which items under "Poses" on the left still show ○ and follow the prompts to complete them

> Up/down tilt at the corners and left/right tilt at the side edges is only the suggested way, because it helps push the board's outer corner into the image corner; the program only checks whether there are board corners inside the image corner and does not restrict the tilt direction.

> **Fisheye cameras**: distortion is largest at the image corners, so it matters even more to push the board all the way to the border; near the border the board looks small and curved, which is normal — it counts as long as it is detected. If the whole board is hard to push to the border, switch to a ChArUco board.

#### What to watch during capture

**Corner & pose coverage** on the left: the 3×3 grid shows the number of saved images at each of the nine positions (red = 0, yellow = not enough, green = done, blue frame = where the board is now); "Poses" below it shows the progress of each row of the table above.

![Corner & pose coverage](docs/images/en/17_coverage_panel.png)

The large prompt over the preview: **blue = move / adjust the tilt, yellow = hold still, green = saved, red = problem** (board incomplete, too small, tilted too much, glare).

![On-screen prompts](docs/images/en/18_guide_prompts.png)

### 4.5 Head stereo extrinsics

![Stereo extrinsics](docs/images/en/15_pose_stereo_v3.png)

* In every image **the whole board must be fully visible in both the left and right views at the same time**; images with the board in only one view are not used (ChArUco may be partly out of frame: ≥ 30% and ≥ 8 corners in each view)
* Keep the board inside the area both cameras can see; too close and it leaves one of the views
* The criteria differ from intrinsics (the board need not touch the borders): the 3×3 positions are counted by the board corners' average position over the two views, 2 images per cell (one image may count for several cells); near (≥ 25% in both views) and far (≤ 15% in both views), 2 images each; left/right and up/down tilt, 3 images each; at least 15 images in total
* Extrinsics use the existing left and right intrinsics, so **calibrate both intrinsics first**

### 4.6 Hand-eye (eye-in-hand)

![Hand-eye](docs/images/en/16_pose_handeye_v3.png)

The camera moves with the arm and the board stays fixed, so **the capture strategy is completely different from intrinsics**:

* **The board, robot base and torso must not move at all**
* **Rotate a lot between groups**: consecutive wrist poses should differ by tens of degrees, and the total rotation span must be at least 30° — the larger the better
* **Rotate about different axes**: turn the wrist about different directions (pitch, yaw, roll about the line of sight) and combine them; always rotating about the same axis gives an unreliable result. **Groups that only translate are almost useless**
* Get **closer to the board**, as long as the whole board stays visible and fills over 50% of the image; also vary where the board is in the image
* With "Joint offset compensation" on, every joint must move noticeably (the left panel shows which joints need more rotation)
* After clicking **Capture** for each group, let go and do not touch the arm. At least 15 groups are needed before you can finish and calibrate (20 with joint offset compensation); 15–20 are recommended
* **Motors after capture**: how the motors are released after each group. **No damping** (default) makes it easy to change the pose, but a raised arm may drop when you let go, so support it; **damped** feels stiff to move, and the arm is less likely to drop
* **Autonomous capture**: instead of positioning the arm by hand and clicking **Capture** for each group, you can let the robot drive the arm through a sequence of poses by itself and capture each group automatically (video: [English](docs/Video/eyeinhand_en.mp4) · [中文](docs/Video/eyeinhand_zh.mp4)). Autonomous capture requires a **ChArUco board of at least 7×10 squares, 35 mm per square** (or larger)

Suggested order: camera looking straight down at the board → tilt the wrist forward / backward / left / right by 20°–35°, one group each → from these poses, roll about the line of sight by ±30°–45° → change height and position, and repeat.

### 4.7 Hand-eye (eye-to-hand: head camera)

This calibrates **the pose of the head camera relative to the link it is mounted on** (`T_link_cam`, left optical frame → head link, see the table in Section 1; the link name is written to `reference_link` in the result).
Under "Hand-eye", set "Mode" to **Eye-to-hand**.

* **Boards held in the hands**: one identical board clamped in each hand, or a board in one hand only; the program works out which board is in which hand from the wrist rotation.
  Both plain chessboards and ChArUco boards are supported: a plain chessboard must have different numbers of inner-corner rows and columns (e.g. 8×6 squares); ChArUco has no such requirement and may be partly covered by the hands,
  but its squares should be 20 px or more in the image and are hardly detected below about 16 px (a plain chessboard only needs 12 px and is easier to detect when the board is small)
* **Calibrate the cameras first**: a stereo head needs the head left and right intrinsics and the head stereo extrinsics; a mono head only needs its intrinsics (calibrated under "Head left camera").
  If usable results exist both on the robot and locally, a dialog lets you choose
* **Capture**: as for eye-in-hand — pose both arms with the boards facing the head camera, then click **Capture**; during the capture both arms, the waist yaw and the head joints are held, **do not touch them**
* **Poses**: rotate the wrists a lot and about different axes between groups (as in Section 4.6). The board is usually small in the head image, so bring it as close to the camera as you can; squares under about 12 px trigger a "board is small" hint.
  On robots with a movable head (R1-A7-D, H2-D, G1+), change the head pitch and yaw over several steps, otherwise the result is only reliable near the head pose used during capture; a G1 must be hung up or propped, as for eye-in-hand
* At least 15 groups (20 with joint offset compensation); the right view is not used for solving, only for checking
* **Autonomous capture**: as for eye-in-hand, you can let the robot drive the arms through a sequence of poses by itself and capture each group automatically (video: [English](docs/Video/eyetohand_en.mp4) · [中文](docs/Video/eyetohand_zh.mp4)). A **6×8, 20 mm ChArUco board** works best here — avoid boards that are much larger or smaller
* **Custom data**: camera fixed, board mounted on the end effector; provide the image folder, an end-effector pose file (the end-effector pose in a reference frame that is **fixed relative to the camera**, same format as eye-in-hand) and the camera intrinsics file; for stereo data, right-view images and the stereo extrinsics can be added for checking
* The calibration result has a **3D view**: the whole robot, the head camera with its field of view, and the boards in both hands, with errors shown group by group. For step-by-step instructions see [Section 9.6](docs/en/09-handeye.md#96-eye-to-hand-head-camera)

### 4.8 Focus check (before calibration)

Under "Focus check", choose the camera (left / right wrist, head left / right) and click **Start focus check**:

* Fix the board in front of the camera; **keep both the camera and the board still** and only turn the lens focus ring
* Keep turning in one direction as prompted; once you have passed the sharpest point and the image gets clearly blurrier, you are told to "Turn the other way"; turn back slowly and stop when "Stop — hold still" appears.
  After holding steady for about 2 s with the sharpness above the target line, "In focus" is shown and the task ends by itself. If the image keeps getting sharper until the ring will not turn any further, click "Ring won't turn (end)"
* Sharpness is only compared within the current focusing session of the same camera; it is not a universal percentage. The result is recorded as an edge width (pixels, smaller is sharper)
* Do not touch the focus ring afterwards; **the intrinsics must be recalibrated after refocusing**

---

## 📚 Detailed Guide

> The sections above cover installation, robot-side preparation and the key points of capturing. **For step-by-step instructions, a description of each area and button of the interface, the acceptance criteria and the FAQ, see the detailed guide below.**

- [5、 🖥️ Interface Overview](docs/en/05-interface.md)
- [6、 🛠️ Settings Before You Start (left panel)](docs/en/06-settings.md)
- [7、 📷 Intrinsic Calibration](docs/en/07-intrinsic.md)
- [8、 🔭 Extrinsic Calibration](docs/en/08-extrinsic.md)
- [9、 🦾 Hand-eye Calibration (eye-in-hand / eye-to-hand)](docs/en/09-handeye.md)
- [10、 ⏺️ Buttons During Live Capture](docs/en/10-capture-buttons.md)
- [11、 ✅ Acceptance](docs/en/11-acceptance.md)
- [12、 📤 Copy Results to the Robot](docs/en/12-copy-to-robot.md)
- [13、 📁 Where Results Are Saved](docs/en/13-results-location.md)
- [14、 ❓ FAQ](docs/en/14-faq.md)

---

## 📋 TODO

- ✅ Eye-to-hand calibration (head camera, including G1)
- ⬜ Hand-eye calibration for waist-locked G1 versions
- ⬜ Support for more systems (e.g. Ubuntu 20.04 and other older glibc versions)

## 🙏 Acknowledgements

This tool uses or builds on the following open-source projects; please refer to each project for its license:

1. three.js: https://github.com/mrdoob/three.js
2. FastAPI: https://github.com/fastapi/fastapi
3. unitree_sdk2_python: https://github.com/unitreerobotics/unitree_sdk2_python
4. Eclipse Cyclone DDS: https://github.com/eclipse-cyclonedds/cyclonedds-python
5. TeleImager: https://github.com/unitreerobotics/teleimager
6. unitree_ros (G1 URDF): https://github.com/unitreerobotics/unitree_ros

<!-- UNICALIB_RELEASE_START -->
## 最新版本：v0.3.0

- Linux x86_64 安装包：[`UNICALIB-0.3.0-x86_64.AppImage`](https://github.com/unitreerobotics/uni_calib/releases/download/v0.3.0/UNICALIB-0.3.0-x86_64.AppImage)
- 校验文件：[`SHA256SUMS-v0.3.0.txt`](https://github.com/unitreerobotics/uni_calib/releases/download/v0.3.0/SHA256SUMS-v0.3.0.txt)
- [查看所有发布版本](https://github.com/unitreerobotics/uni_calib/releases)

下载后运行：

```bash
chmod +x UNICALIB-0.3.0-x86_64.AppImage
./UNICALIB-0.3.0-x86_64.AppImage
```

> 开发者可以使用已安装 Git LFS 的 `git clone` 获取仓库中的 AppImage。
<!-- UNICALIB_RELEASE_END -->
