[← Back to README](../../README.md)

## 9、 🦾 Hand-eye Calibration (eye-in-hand / eye-to-hand)

* **Eye-in-hand**: camera on the wrist, board fixed — Sections 9.1–9.4
* **Eye-to-hand**: the head camera looks at boards held in the hands — Section 9.6

### 9.1 Preparation

* **The board is fixed**; do not move the base
* Have the robot's URDF ready: this repo's [`urdf/`](../../urdf/) folder provides G1 (29 DoF), G1_D, R1-A7-D and H2-D (not bundled in the AppImage); see the table in Section 1. Waist-locked G1 versions are not supported yet
* First **calibrate the wrist camera's intrinsics and copy them to the robot** (hand-eye calibration reads the wrist intrinsics from `/home/unitree/calib/uniclib_calibration.json` on the robot)
* **Use a wired connection to the robot**: joint data and hold commands go over DDS from this PC; if no joint data arrives for 0.3 s the hold is released automatically
* **G1**: the torso must be fixed (hung or propped) during calibration; the legs are not controlled while the arm is held
* **R1-A7-D**:
  * At the start the program **switches the robot into debug mode** (the arms may go limp — support them or put them in a safe position first). It does **not switch back automatically**; reboot the robot to restore normal motion control
  * The lift must be homed, otherwise calibration is refused
* **H2-D**:
  * The lift is taken as 0; the program neither reads nor controls it, so **the lift must not move during capture** (the program cannot notice if it is bumped)
  * Motion control does not need to be released

### 9.2 Live from robot

Calibration type **Hand-eye**, data source **Live from robot**:

![Hand-eye - live](../images/en/08_handeye_robot.png)

| No. | Purpose |
|---|---|
| 1 | Mode: Eye-in-hand (camera on the wrist, board fixed); for eye-to-hand see 9.6 |
| 2 | URDF file: path to the robot's URDF (G1_D / G1 29 DoF / R1-A7-D / H2-D) |
| 3 | Browse: opens the file picker to choose a `.urdf` file |
| 4 | Joint offset compensation: also estimates joint zero offsets (on by default, needs at least 20 groups) |
| 5 | Arm: left / right |
| 6 | **Capture & calibrate**: starts group-by-group capture; use the **Capture** button above the preview for each group (Section 10) |

Below "Joint offset compensation" there is also **Motors after capture**: how the motors are released after each group, no damping (default) or damped, see Section 4.6.

Steps:

1. Choose the URDF and arm, click **Capture & calibrate**. The page first shows the robot model and kinematic chain recognized from the URDF; capture starts after you confirm
2. Move the arm by hand to a pose where the whole board is visible in the wrist camera
3. Click **Capture** above the preview, then **let go**: the program holds this arm in place, waits for it to settle, captures for about 1 s, then releases it (about 4 s in total).
   **Do not touch the arm during capture.**
4. Repeat steps 2–3, rotating tens of degrees between groups about different axes (total rotation span ≥ 30°)
5. At least 15 groups are needed to finish (20 with joint offset compensation); 15–20 recommended. See 4.6 for how to choose poses
6. Groups that fail (too much jitter / drift, board not detected) are not saved and the reason is shown; **Undo last group** removes the latest group

> Hold safety: before enabling, the program checks that nothing else is controlling the arm; gains ramp up gradually; the hold is released immediately on large joint deviation or speed, interrupted joint data, program exit, or when you click Stop.

### 9.3 Custom data

Calibration type **Hand-eye**, data source **Custom data (local images)**:

![Hand-eye - custom](../images/en/09_handeye_custom.png)

| No. | Purpose |
|---|---|
| 1 | Mode: Eye-in-hand |
| 2 | Image folder: board images from the wrist camera (board fixed) |
| 3 | End-effector pose file: wrist pose for each image (format below) |
| 4 | Pose translation unit: metres (m) / millimetres (mm) |
| 5 | Camera intrinsics file: `calib.json`, must contain `camera_model` |
| 6 | **Calibrate**; results are saved locally only |

The **Browse** buttons next to 2, 3 and 5 open the picker.

Poses are matched to images by file name, in either format:
* Text: one line per image, `filename x y z qx qy qz qw` (comma or space separated, `#` for comments, translation in m or mm)
* JSON: `{"000001": 4×4 matrix | [x,y,z,qx,qy,qz,qw] | {"position", "quaternion"}}`

### 9.4 Viewing the result

**3D view** in the result panel shows the robot, the calibrated camera position and field of view, and the board; you can step through the captured poses group by group and compare with the real robot.
The link the result is relative to (the wrist, `<left|right>_wrist_yaw_link`) is written to `reference_link` in the result file and also shown on the results page.

> If joint offset estimation is on and you use the compensated result, forward kinematics must use **actual joint angle = reading + offset**.


### 9.5 Other robots

Live capture needs to know where each joint is read from (lowstate motor index, lift / waist topics) and how to hold the arm.
This is built into the program per robot model; currently only **G1_D, G1 (29 DoF), R1-A7-D and H2-D** are supported (for both eye-in-hand and eye-to-hand).

* **How the model is recognized**: first by the URDF's `<robot name>`, then by checking the number, type and axis of the movable joints on `<base_link> → <left/right>_wrist_yaw_link`;
  if the name is not recognized, the joints are matched against each model
* **Other robots** (including waist-locked G1, the 23-DoF G1 and other models): before capture starts you get "The selected URDF … matches no supported robot model"
  or "… but the joint check failed". **Capture cannot start**, and the robot is never connected to or driven
* **Use "Custom data" instead** (9.3), which works with any robot:
  1. Fix the board and move the arm through different poses (as in 4.6). For each pose take one image with the wrist camera and record the wrist (end-effector) pose in the robot base frame
     (computed with that robot's own SDK / forward kinematics); write the poses in the format of 9.3
  2. Prepare the wrist camera's intrinsics file `calib.json` (e.g. from "Intrinsics" calibration first)
  3. Choose the image folder, pose file, translation unit and intrinsics file, then click **Calibrate**. The result is saved locally in `handeye/custom/<time>/handeye.json`
     and is not copied to the robot automatically
* Live support for a new robot model requires adding that model's configuration to the program (joint ↔ lowstate index mapping, lift / waist topics, hold gains, …)
  and releasing a new AppImage; please contact the developers

### 9.6 Eye-to-hand (head camera)

Calibrates **the pose of the head camera relative to the link it is mounted on** (`T_link_cam`, left optical frame → head link); the camera pose in the base frame is
`T_base_cam(q) = FK(base_link → head link, q) · T_link_cam`. Supported: G1_D and G1 (29 DoF) (`head_link`, fixed head), R1-A7-D (`head_yaw_Link`) and H2-D (`head_yaw_link`); the link name is written to `reference_link` in the result.

**Preparation**

* **Board**: plain chessboard or ChArUco. A plain chessboard must have different inner-corner rows and columns (e.g. 8×6 squares), otherwise a 90° rotation ambiguity remains; ChArUco has no such requirement and may be partly covered by the hands (≥ 30% and ≥ 8 corners), but its squares should be 20 px or more in the image and are hardly detected below about 16 px. Clamp one **identical** board in each hand, or use only one hand; the boards **must not slip**.
  The program works out which board is in which hand; on a plain chessboard a red dot next to corner id 0 is used to fix the board orientation (not needed for ChArUco, whose corner ids are unique)
* **Camera calibration**: a stereo head needs the head left and right intrinsics and the head stereo extrinsics (the right view is only used for checking); a mono head only needs its intrinsics (treated as the left camera, calibrated under "Intrinsics → Head left camera").
  At start the program looks on the robot and locally; if both are usable a dialog lets you choose, and if neither is, it cannot start
* URDF, wired connection, fixing the G1 torso, R1-A7-D debug mode etc. are as in 9.1

**Live from robot**

Calibration type **Hand-eye**, data source **Live from robot**, mode **Eye-to-hand**; choose the URDF file, tick "Joint offset compensation" if wanted (at least 20 groups), choose "Motors after capture" (no damping / damped) and click **Capture & calibrate**.
The page first shows the recognized robot model, the link carrying the head camera and the head joints; capture starts after you confirm.

1. Pose both arms (and the head, on robots with a movable head) so the boards face the head camera
2. Click **Capture** and **let go**: both arms, the waist yaw and the head joints are held, and released automatically after about 4 s. **Do not touch them during capture**
3. Change the pose and repeat; at least 15 groups (20 with joint offset compensation), then click **Finish & calibrate**

Poses:

* Change the pose of both hands every group, rotate the wrists about different axes, and vary position and distance; the two boards must not occlude each other or be covered by the hands (a ChArUco board may be partly covered)
* The larger the board in the image, the better: squares should be 12 px or more for a plain chessboard and 20 px or more for ChArUco (a "board is small" hint appears otherwise)
* On robots with a movable head (R1-A7-D, H2-D), change head pitch and yaw over several steps, otherwise the result is only reliable near the head pose used during capture; G1_D and G1 have a fixed head
* The lift and waist cancel out in the relative kinematics and may move during capture

> The hold gains of R1-A7-D and H2-D have been verified on real robots in eye-to-hand capture; the head motor indices and directions of R1-A7-D have not been checked separately yet. Eye-to-hand on G1 has not been verified on a real robot yet.

**Custom data**

Data source **Custom data**, mode **Eye-to-hand**: the camera is fixed and the board is mounted on the robot's end effector. You need:

* An image folder (images from one camera)
* An end-effector pose file: the pose of the end effector (the link holding the board) in a reference frame **fixed relative to the camera**, in the format of 9.3
* The camera intrinsics file (`calib.json`, must contain `camera_model`)
* Stereo (optional): right-view image folder, right intrinsics and the stereo extrinsics file (`cameras_info.json`, reference camera must be `head_left`). Left and right images are paired by file name; the left view is solved, the right view is used for checking

The result is the camera pose in that reference frame; it is saved locally only and joint offsets are not estimated.

**Result**

* Acceptance items: hand-eye reprojection RMS, number of groups, wrist rotation span per hand; "Expected positioning error" is the leave-one-out error converted to millimetres at the calibration distance
* **3D view**: the whole robot, the head camera and field of view, the boards in both hands; step through groups and see each hand's error per group
* Saved in `handeye/head/<time>/handeye.json` (`T_link_cam`, plus `T_link_cam_right` for stereo, the link it is relative to `reference_link`, board poses in each hand, joint offsets, …);
  after copying to the robot it is `handeye.head` in the merged file
* When using the compensated result, forward kinematics must use **actual joint angle = reading + offset**
