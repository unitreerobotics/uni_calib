# 手眼标定用 URDF

手眼标定（机器人实时采集）时在页面上选择对应机器人的 URDF 文件。这里只放 URDF 与其引用到的网格，不打包进 AppImage。

| 目录 | URDF | 机型 | 说明 |
|---|---|---|---|
| `g1_description/` | `g1_29dof_rev_1_0.urdf` | G1（29 自由度） | 来源见 `SOURCE.txt`（unitree_ros），未修改 |
| `g1_pl_description/` | `g1_pl.urdf` | G1+ | 来源见 `SOURCE.txt`（unitree_ros），2 自由度头部版本，未修改 |
| `g1_d_description/` | `g1_d.urdf` | G1_D | 未修改 |
| `r1_d_description/` | `r1_d_with_dex1_1.urdf` | R1-A7-D（Dex1 夹爪） | 含腕部相机 link（`*_dex1_camera_link`），用于与标定结果比较 |
| `h2_d_description/` | `h2d.urdf` | H2-D（Dex1 夹爪） | 腰部俯仰转轴 −Y；腕部俯仰 / yaw 关节的位置与转轴与 unirobot 的 `robot_assets/compositions/h2_d_flagship/dex1_1/robot.urdf`（b04c042e 起，按 unitree_ros 把腕部俯仰轴向远端移 41 mm）一致，其余关节转轴含微小倾斜；`h2d.xml` 为 MuJoCo 模型，来自 unitree_ros，与该 URDF 不同步，标定不使用 |

* 机型按 URDF 的 `<robot name>` 识别（`g1_29dof*` → G1，`g1_pl` → G1+，`G1_D*` → G1_D，`R1_A7_D*` / `R1_D*` → R1-A7-D，`H2D*` / `H2_D*` → H2-D，不分大小写），再逐个核对运动链上的关节；名称认不出时只按关节匹配。
* 正运动学只用 URDF 文件本身；`meshes/` 只用于结果的“3D 查看”。
* URDF 中的手（G1 橡胶手、G1_D 灵巧手、Dex1 夹爪）不参与标定，3D 查看中也不显示。
* 网格按 URDF 中的 `meshes/<文件名>` 相对路径查找，移动目录时请保持 URDF 与 `meshes/` 的相对位置不变。
