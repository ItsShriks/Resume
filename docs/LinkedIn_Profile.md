# LinkedIn profile: text to paste

Everything here comes from refs/. Paste field by field. Character limits are noted where LinkedIn has them.

## Headline (max 220 characters)

Robotics Engineer | ROS 2 integration, navigation & SLAM, whole-body control | C++ / Python | M.Sc. Autonomous Systems (H-BRS) | Open to full-time roles from Jan 2027

## Location

Bonn, North Rhine-Westphalia, Germany

## Open to work (visible to recruiters only)

Job titles: Robotics Software Engineer, Robotics Systems Engineer, Autonomous Systems Engineer, Robot Navigation Engineer, Robotics Integration Engineer
Start date: January 2027, full time
Locations: Germany, remote, and the places you are applying to (for example Abu Dhabi, Mumbai)

## About (max 2,600 characters)

I build and integrate ROS 2 software on real robots: sensor and actuator bring-up, navigation and SLAM, whole-body control and perception.

At the Humanoid Robots Lab of the University of Bonn I am the main developer of the ROS 2 stack for Steve, a mobile manipulator with an omnidirectional base, a UR5e arm, two LiDARs, an IMU and several cameras. I integrated the hardware over serial and CANopen so the robot comes up hands-off at power-on, and the same code runs in Gazebo, MuJoCo and on the real robot. I also wrote its 9-DOF whole-body controller, which holds the gripper at 0.01 cm RMS error while the base moves (0.55 cm with the weighted QP it replaced). My master thesis builds on this: a visibility-aware MPC planner coupled with a TSID controller, so the robot grasps while it keeps driving.

Before my master's I worked full time for two years at Sakar Robotics in Pune. As robotics engineer and Scrum Master of a 10-member team I integrated LiDAR, IMU and encoders with ROS / ROS 2 navigation, turned CAD into URDF models for simulation and owned hardware commissioning. We contributed to 7 autonomous platforms and delivered 2 end-to-end.

With the b-it bots RoboCup@Home team I built person following on the Toyota HSR (75% tracking success), and the team completed "Help Me Carry" at RoboCup German Open 2025.

Tools I use every day: C++17, Python, ROS 2, Nav2, OpenCV, PyTorch, Open3D, MuJoCo, Gazebo, Docker and CMake. English C2, German B2.

I finish my M.Sc. in Autonomous Systems at Hochschule Bonn-Rhein-Sieg in February 2027 and am looking for full-time robotics roles from January 2027. I am open to relocating.

Portfolio: itsshriks.github.io
GitHub: github.com/ItsShriks

## Contact info: websites

- https://github.com/ItsShriks (Personal)
- https://itsshriks.github.io (Portfolio)

## Featured

1. Portfolio website: https://itsshriks.github.io
2. github.com/ItsShriks/steve_wbc (whole-body controller)
3. A real-robot video of Steve, if you post one

## Experience (newest first)

### Student Assistant · Navilan Solutions
Jul 2025 – Apr 2026 · Bonn, Germany · Part-time
- Built a fully offline document layout detector and OCR ensemble (DocTR, Tesseract, EasyOCR) for low-end CPUs: 90–95% accuracy on multilingual text and tables.
- Shipped multithreaded C++/Qt applications (CMake) and Python services with Docker, automated tests and CI/CD quality gates.
- Fine-tuned YOLOv11 on synthetic invoice images for document-field detection.
Skills: C++, Qt, Python, Docker, CI/CD, OCR

### Research Assistant · Hochschule Bonn-Rhein-Sieg
Oct 2024 – Apr 2025 · Bonn, Germany · Part-time
- Built CUDA-accelerated 3D point cloud segmentation for UAV LiDAR data in C++ and Python (PyTorch, Open3D) on embedded Linux / GPU hardware.
- Trained PointNet / PointNet++ on geometric pseudo-labels (0.80 validation mIoU, preliminary, against pseudo-labels) and registered field annotations to LiDAR with RANSAC + ICP at 98.8% inliers (0.11 m RMS).
- Root-caused sensor timing jitter and measurement anomalies.
Skills: PyTorch, Open3D, CUDA, point clouds, LiDAR

### Robotics Engineer, Technical Associate & Centre Manager · Sakar Robotics / HunarPro Hub
May 2021 – May 2023 · Pune, India · Full-time
- Integrated LiDAR, IMU and encoders, coordinate frames and ROS / ROS 2 navigation on autonomous robots: contributed to 7 platforms, 2 delivered end-to-end.
- Scrum Master for a 10-member engineering team; owned hardware commissioning and configuration management.
- Turned Fusion 360 / Inventor assemblies into collision meshes and simulation-ready URDF models; built object detection with YOLO and TensorFlow.
- Mentored robotics teams, helped build automation labs and supported IndiaSkills Mobile Robotics training.
Skills: ROS, ROS 2, LiDAR, sensor integration, URDF, Scrum

### Lead Researcher / Hardware Development Researcher · LearnByResearch
May 2021 – Dec 2021 · Remote
- Designed and analysed a 3-DOF picking manipulator with kinematic analysis and simulation in SolidWorks and CATIA.
- Built a low-cost LiDAR scanner and SLAM workflow for indoor mapping. Both were published (IEEE, IJISET).
Skills: SolidWorks, CATIA, LiDAR, SLAM

### Robotics System Intern · SSIG Manufacturing Advancements Pvt. Ltd.
May 2019 – Jul 2019 · Pune, India · Internship
- Programmed ABB IRB1320 robots in RAPID / RobotStudio for pick-and-place sequences with execution monitoring.
- Calibrated tool centre points and integrated industrial I/O with PLC monitoring.
Skills: ABB RAPID, RobotStudio, PLC

## Education

### Hochschule Bonn-Rhein-Sieg
Master of Science, Autonomous Systems · Oct 2023 – Feb 2027 (expected)
Thesis: Coupling Visibility-Aware MPC with TSID for Continuous Mobile Manipulation.
Activities: b-it bots @Home (RoboCup@Home team), official member since Oct 2024. DAAD scholarship.

### Symbiosis Skills And Professional University
Bachelor of Technology, Mechatronics Engineering · Jul 2018 – Jun 2022 · CGPA 8.787 / 10
Thesis: Waste Separation System with a Robotic Manipulator.
Activities: co-founder of the Robo Club and Solar Club; team mentor for the IndiaSkills Mobile Robotics team.

## Projects (link each to its GitHub repo and associate it with H-BRS)

1. Steve: mobile manipulator integration & whole-body control (Mar 2026 – present; continues the Robot Butler student lab, Oct 2025 – Feb 2026), github.com/ItsShriks/steve_ros2_ws
   Integrated base, UR5e, gripper, dual LiDARs, cameras and IMU over serial and CANopen into one ROS 2 stack. Nav2 with SLAM Toolbox / AMCL, 3D RTAB-Map and a custom EKF. Same code in Gazebo, MuJoCo and on the real robot.
2. Steve: whole-body control & active perception, github.com/ItsShriks/steve_wbc
   9-DOF strict task hierarchy: 0.01 cm RMS end-effector error while the base orbits (0.55 cm for a weighted QP), 10–13 ms per solve. Figure-8 at 0.12 cm RMS on the real UR5e.
3. Master thesis: grasping while driving with MPC + TSID (Apr 2026 – present), github.com/ItsShriks/steve_ros2_ws
4. b-it bots @Home: person following on the Toyota HSR (Oct 2024 – present)
   75% tracking success; team completed "Help Me Carry" at RoboCup German Open 2025.
5. JungleLook: label-free LiDAR forest segmentation (Oct 2024 – Sep 2026), github.com/ItsShriks/JungleLook
6. Collective (swarm) robotics in ARGoS (Apr – Jun 2025), github.com/ItsShriks/Collective_Robotics

## Publications

- Design and Analysis of Strawberry-Picking Industrial Robotic Arm. IEEE, Dec 2022.
- Techniques in Improving Quality and Speed of 3D Printing. IJRTI, Apr 2023.
- Waste Management Robotic Arm using MATLAB and Raspberry Pi. NCETIR, Jun 2022.
- Development of Low-Cost LiDAR Scanner for Indoor Mapping. IJISET, Dec 2021.

## Top skills (5, the LinkedIn maximum)

1. ROS 2
2. C++
3. SLAM
4. Sim2Real
5. OpenCV

Others to add: Python, Nav2, Gazebo, MuJoCo, PyTorch, Open3D, Sensor Fusion, Extended Kalman Filter, Whole-Body Control, Model Predictive Control, MoveIt, Docker, CMake, Git, Linux, CUDA, Behavior Trees, Serial Communication, Embedded Systems, Scrum.

## Languages

English (full professional), German (professional working, B2), Hindi (native), Marathi (native)

## Certifications

- Machine Learning, online specialisation (final score 91%)
- Advanced C++ Programming & Optimization for Robotic Systems
- Python for Robotics Applications
- MATLAB certified
