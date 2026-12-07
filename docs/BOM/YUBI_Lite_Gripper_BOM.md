# YUBI Lite Gripper Bill of Materials

This BOM lists the YUBI Lite Gripper printed parts for one SO-101 arm.
Select either the right-hand or left-hand finger pair.
For the supported camera configurations, see the
[YUBI Lite Gripper README](../YUBI_Lite_Gripper/README.md).

## 3D-Printed Parts

| No. | Part No. | Type | Part name | Qty. | Material | Remarks | File basename |
| ---: | --- | --- | --- | ---: | --- | --- | --- |
| G1 | YUBI_Lite_Gripper_UpperPlate | 3D-PRINTED | Gripper upper plate | 1 | PLA | YUBI Lite Gripper only | `YUBI_Lite_Gripper_UpperPlate` |
| G2 | YUBI_Lite_Gripper_UnderPlate | 3D-PRINTED | Gripper under plate | 1 | PLA | YUBI Lite Gripper only | `YUBI_Lite_Gripper_UnderPlate` |
| G3 | YUBI_Lite_R_Gripper_Finger_R | 3D-PRINTED | Right finger | 1 | PLA | Right-hand gripper | `YUBI_Lite_R_Gripper_Finger_R` |
| G4 | YUBI_Lite_R_Gripper_Finger_L | 3D-PRINTED | Left finger | 1 | PLA | Right-hand gripper | `YUBI_Lite_R_Gripper_Finger_L` |
| G5 | YUBI_Lite_Gripper_Flap_R | 3D-PRINTED | Right flap | 1 | PLA | YUBI Lite Gripper only | `YUBI_Lite_Gripper_Flap_R` |
| G6 | YUBI_Lite_Gripper_Flap_L | 3D-PRINTED | Left flap | 1 | PLA | YUBI Lite Gripper only | `YUBI_Lite_Gripper_Flap_L` |
| G8 | YUBI_Lite_L_Gripper_Finger_R | 3D-PRINTED | Right finger | 1 | PLA | Left-hand gripper | `YUBI_Lite_L_Gripper_Finger_R` |
| G9 | YUBI_Lite_L_Gripper_Finger_L | 3D-PRINTED | Left finger | 1 | PLA | Left-hand gripper | `YUBI_Lite_L_Gripper_Finger_L` |

For a right-hand gripper, use G3 and G4. For a left-hand gripper, use G8 and
G9. Both configurations use G1, G2, G5, and G6. The first `R` or `L` after
`YUBI_Lite_` identifies the gripper hand; the final letter identifies the
finger.

Use the [STEP directory](../../STEP/gripper/lite/) for CAD and the
[STL directory](../../STL/gripper/lite/) for printing.

### Optional ELP Camera Upper Plate

| No. | Part No. | Type | Part name | Qty. | Material | Remarks | File basename |
| ---: | --- | --- | --- | ---: | --- | --- | --- |
| G7 | YUBI_Lite_Gripper_UpperPlate_ELP | 3D-PRINTED | Gripper upper plate | 1 | PLA | ELP camera option; replaces G1 | `YUBI_Lite_Gripper_UpperPlate_ELP` |

Use G1 for the standard Innomaker camera or G7 for the ELP camera specified in
the [original YUBI Gripper BOM](YUBI%20Gripper_DYNAMIXEL_BOM.md). Print one
upper plate per gripper.

## SO-101 Components

Use a Feetech STS3215 servo and follow the [SO-101 documentation](https://github.com/TheRobotStudio/SO-ARM100)
for the motor controller, wiring, and other arm-side components. Verify
compatibility with the SO-101 integration before sourcing other hardware from
the [original YUBI Gripper BOM](YUBI%20Gripper_DYNAMIXEL_BOM.md).
