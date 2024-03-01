Note:The following content is a machine-translated version. Please refer to it with caution. The human-reviewed version will be updated later.

**User Manual for Palletizing Process Package**

This document serves as a user manual for the palletizing process package. The main steps and illustrations are based on JAKA v1.7.1 controller software. There may be some differences with version 1.7.0. Additional steps or considerations will be indicated below the steps when necessary. Also, the steps in the following guide are all based on palletizing. When the dismantling function is needed, simply set the pickup point as the placement point (actually displayed as the pickup point in the software).

<!-- [English document](./en/README.md) -->
- [User Guide](#user-guide)
  - [Coordinate System Calibration](#coordinate-system-calibration)
  - [Creating Pallet Patterns](#creating-pallet-patterns)
  - [Editing Programs](#editing-programs)
- [Advanced Guide](#advanced-guide)
- [FAQs](#faqs)

## User Guide    

### Coordinate System Calibration

Before using the palletizing package, it is necessary to **calibrate the pallet coordinate system** and **calibrate the vacuum gripper (clamp) tool coordinate system**. The purpose of this step is to establish the relationship between the pallet and the gripper.

- Calibrating the Pallet Coordinate System  
  We need to find a corner of the pallet to set up a user coordinate system, which serves as the pallet coordinate system, usually the corner where the pallet is positioned. The advantage of doing this is that even if the size of the pallet changes, recalibration is not required.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/托盘坐标示意.png"/></div>

  In a dual pallet system, when setting up symmetric coordinate systems, one side's Z-axis of the coordinate system will be downward (pointing to the ground).

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/双托盘坐标系.png"/></div>

    Note: The pallet coordinate system needs to be calibrated on the surface of the pallet, not on the bottom corner.

- TCP Calibration  
   
  As shown in the figure below, the vacuum gripper (clamp) should be taught to the grabbing position, where the center of the box's surface becomes the origin of the tool coordinate system, with the width direction of the box as the X-direction and the length direction of the box as the Y-direction.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/标定TCP.png"/></div>

### Creating Pallet Patterns

Drag a palletizing instruction block from the instruction bar and click on the block to enter the pallet pattern management page.

- Click "Create New Pattern" and enter a pattern name to create a new pattern.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/新建垛型.png"/></div>

After creation, we will define the pattern through 4 steps.

**Step 1: Define the Box**  

Enter the length, width, height, and weight of the box. The payload will be adjusted according to this weight during the palletizing process.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/定义箱子.png"/></div>

**Step 2: Define the Pallet**  

Select a preset standard pallet size or enter custom pallet dimensions.   
- Pallet User Coordinate System Z-axis Reversal  
  Whether to check depends on whether the Z-axis of the pallet coordinate system points to the ground. If unsure, refer to the previous section on pallet coordinate system calibration.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/定义托盘.png"/></div>

**Step 3: Define the Pattern**  

The pattern definition page supports adding new layer types and pads.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/新建层型.png"/></div>

Click the + button to create a new layer type, then enter the layer type editing page.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/层型编辑.png"/></div>

In this page, the gray area represents the pallet. Clicking on "new box" will generate a new box next to the pallet. The direction marked with a blue bar on the box represents the Y-positive direction of the tool (TCP), so when picking up materials, make sure to adjust the angle of the tool to point its Y-positive direction to the correct position.

- Position Adjustment  
You can enter specific values in the coordinate bar to adjust the position of the box, or you can directly drag the box to the desired position on the pallet, double-click the box to adjust the rotation angle. While dragging the box, there will be guide lines and snapping effects when it gets close to other boxes. Boxes cannot overlap, and when overlap is detected, the currently moving box will be reset to its position before dragging.

- Deletion  
If you want to delete redundant boxes, you need to select them first.
- Cancel  
Clicking cancel will not save the changes you just made, and it will return directly to the pattern page.    
- Save and Exit  
Clicking save and exit will save the changes made just now.

    Tip: During palletizing, the boxes will be stacked in ascending order of their IDs.

After editing all types of layers, you can quickly complete the entire pattern by copying layers.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/复制层型.png"/></div>

When you want to adjust the order of layers in the pattern, you can simply drag them.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/调整层顺序.png"/></div>

**Step 4: Palletizing Parameter Settings**  

The palletizing parameter settings section contains many components, mainly including "Signal Settings", "Key Point Settings", "Lift Coefficient Settings", "Material Placement Offset Settings", "Delay Settings", and "Motion Settings". Only the `Box Pickup Point` and `Pallet Entry Point` in the "Key Point Settings" are mandatory, while the rest of the parameters can be configured and adjusted according to actual needs.

**Signal Settings**  
All input signals (DI) below are effective at high level, and checkboxes and configurations should be based on actual signal usage.

- Box in Place: Continuous waiting for this signal above the pickup point, continue running when the signal is high.
- Box Missing: Output high level signal when the box in place signal is low.
- Pallet in Place: Continuous waiting for this signal after reaching the pallet entry point, continue running when the signal is high.
- Pallet Missing: Output high level signal when the pallet in place signal is low

.
- Safety Door: If there is no safety door installed, you can disable it by unchecking the checkbox.
- Handshake: Handshake signals are used to wait for the interaction of other devices. It is often used in conjunction with output signals. When the processing is completed, output a high level signal to prompt other devices to perform subsequent actions. When the action is completed, the device sends a high level signal to return the handshake signal.

**Key Point Settings**  

- Box Pickup Point: The tool center point (TCP) of the robot when picking up the box. For single boxes, the X and Y values are generally the center of the box.
- Pallet Entry Point: The entry point of the pallet when entering the pattern. It is generally the corner of the pallet and is used as the origin point of the pallet coordinate system.
- Pallet Exit Point: The exit point of the pallet when leaving the pattern. This point is used to determine when the pattern has been fully palletized.

**Lift Coefficient Settings**  

The lifting coefficient setting page is used to set the lifting action of the robot's tool. The top box must be lifted a certain height to avoid the phenomenon of sliding or sticking between the boxes during the stacking process.

**Material Placement Offset Settings**  

The material placement offset setting page is used to set the offset position of the box when placing materials. Due to the manufacturing errors of the tool, the accuracy of the tool's teaching, and the accuracy of the palletizing position, the actual placement position of the box may deviate from the preset position. Therefore, it is necessary to fine-tune the placement position.

**Delay Settings**  

The delay setting page is used to set the waiting time after the tool completes each action, such as picking up materials, placing materials, etc. This time is used to wait for the completion of the material placement action.

**Motion Settings**  

The motion setting page is used to set the speed, acceleration, and deceleration of the robot during motion. Different motions may require different speeds, accelerations, and decelerations. For example, when the robot is moving with high-speed materials, the speed needs to be increased to improve work efficiency, while when the robot is moving with high-speed materials, the acceleration needs to be reduced to avoid collision and safety hazards.

- Save  
Click the "save" button to save the parameters just set.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/垛型参数.png"/></div>

After the above steps are completed, click "save" to save the pattern.

### Editing Programs  

The editing program can be divided into three parts: editing the main program, editing the function program, and setting the main program.

- Editing the Main Program  
  Double-click the program to enter the editing page, where you can directly edit and modify the main program.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/编辑主程序.png"/></div>

- Editing the Function Program  
  Double-click the function block to enter the function block editing page, where you can directly edit and modify the function program.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/编辑功能程序.png"/></div>

- Setting the Main Program  
  In the program editing page, click "add" to select the desired function block to add to the main program, and then set the parameters according to the requirements.

<div align="center"><img width="800"  src="https://github.com/JakaCobot/Palletizers/blob/main/img/设置主程序.png"/></div>

After the editing is completed, click "save" to save the program.

## Advanced Guide

This section provides advanced guidance for users who are already familiar with the basic operation of the palletizing process package.

- **Multi-Tool Operations**  
  In the scenario of multi-tool operations, the palletizing process package supports the use of multiple tools for palletizing. Each tool corresponds to a different pattern, allowing for flexible and efficient palletizing operations.

- **Special Scenario Handling**  
  The palletizing process package also provides solutions for special scenarios, such as handling irregular-shaped boxes, handling fragile items, handling items with specific stacking requirements, etc. Users can customize the palletizing process according to the specific needs of their production line.

- **Optimization Techniques**  
  Users can optimize the palletizing process package by fine-tuning parameters such as speed, acceleration, and deceleration, as well as optimizing the placement position and lifting action of the robot's tool. By continuously optimizing the palletizing process, users can improve production efficiency and reduce operating costs.

## FAQs

This section addresses frequently asked questions about the palletizing process package.

1. **Q: Can the palletizing process package handle boxes of different sizes and weights?**  
   A: Yes, the palletizing process package supports handling boxes of different sizes and weights. Users can define the dimensions and weight of each box in the pattern definition process, and the palletizing process package will automatically adjust the palletizing process accordingly.

2. **Q: How many patterns can be stored in the palletizing process package?**  
   A: The number of patterns that can be stored in the palletizing process package depends on the storage capacity of the controller. In general, the palletizing process package can store a large number of patterns to meet the needs of different production lines.

3. **Q: Can the palletizing process package be integrated with other systems, such as warehouse management systems or ERP systems?**  
   A: Yes, the palletizing process package can be integrated with other systems through various communication interfaces, such as Ethernet, Modbus, or OPC UA. This allows for seamless data exchange between the palletizing system and other systems, enabling better coordination and management of the production process.

4. **Q: Is training required to use the palletizing process package?**  
   A: While some basic training may be beneficial for new users, the palletizing process package is designed to be user-friendly and intuitive, allowing users to quickly learn and operate the system with minimal training.

5. **Q: Can the palletizing process package be customized to meet specific requirements?**  
   A: Yes, the palletizing process package can be customized to meet the specific requirements of different production lines. Our technical team can work with users to tailor the palletizing process package to their exact needs.

