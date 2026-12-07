# YUBI Lite Gripper

The YUBI Lite Gripper provides right- and left-hand finger sets for the
[SO-101 arm](https://github.com/TheRobotStudio/SO-ARM100). It uses the SO-101
Feetech STS3215 servo.

## CAD and Printed Parts

The CAD directories contain the individual parts in
[STEP](../../STEP/gripper/lite/) and [STL](../../STL/gripper/lite/) format.
See the [YUBI Lite Gripper BOM](../BOM/YUBI_Lite_Gripper_BOM.md) for quantities
and the other hardware references.

Print one upper plate for the camera you plan to use. The standard
`YUBI_Lite_Gripper_UpperPlate` fits the Innomaker camera.
`YUBI_Lite_Gripper_UpperPlate_ELP` fits the ELP camera specified in the
[original YUBI Gripper BOM](../BOM/YUBI%20Gripper_DYNAMIXEL_BOM.md).

Select the two fingers for the intended hand. In a finger filename, the first
`R` or `L` identifies the gripper hand and the final `R` or `L` identifies the
finger. The upper plate, under plate, and flaps are shared by both hands.

| Printed part | Right-hand gripper | Left-hand gripper | File basename |
| --- | ---: | ---: | --- |
| Upper plate, Innomaker camera (standard) | 1 | 1 | `YUBI_Lite_Gripper_UpperPlate` |
| Under plate | 1 | 1 | `YUBI_Lite_Gripper_UnderPlate` |
| Right-hand right finger | 1 | - | `YUBI_Lite_R_Gripper_Finger_R` |
| Right-hand left finger | 1 | - | `YUBI_Lite_R_Gripper_Finger_L` |
| Left-hand right finger | - | 1 | `YUBI_Lite_L_Gripper_Finger_R` |
| Left-hand left finger | - | 1 | `YUBI_Lite_L_Gripper_Finger_L` |
| Right flap | 1 | 1 | `YUBI_Lite_Gripper_Flap_R` |
| Left flap | 1 | 1 | `YUBI_Lite_Gripper_Flap_L` |

Use the [SO-101 documentation](https://github.com/TheRobotStudio/SO-ARM100)
to select the servo, controller, wiring, and other arm-side components. Verify
the fit and interface before reusing any other hardware from the
[original YUBI Gripper BOM](../BOM/YUBI%20Gripper_DYNAMIXEL_BOM.md).

## License and Modification Notice

The YUBI Lite Gripper files are derived from the original YUBI Gripper design.

- Original copyright: Copyright 2026 Toyota Motor Corporation
- Modified by: Jumpei Arima
- Modification date: [2026-10-16]
- Source location: https://github.com/Toyota/yubi-hw
- License: CERN-OHL-W v2

The modified CAD set provides printed parts for SO-101 integration and upper
plates for the Innomaker and ELP cameras.
