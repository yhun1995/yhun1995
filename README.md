# Hi, I'm Young Hun Chung 👋

**Robotics control researcher · Disturbance observers · Gimbal / inertially stabilized platforms · Mobile robots**

I'm an integrated M.S./Ph.D. student at the Motion Control Lab, DGIST (advisor: Prof. Sehoon Oh). My research is about keeping things steady when the base they sit on keeps moving: gimbals on vehicles, sensors on mobile robots and, next, manipulators on moving platforms. I design robust controllers around disturbance observers (DOB), analyze them, and validate them in hardware experiments.

[![Email](https://img.shields.io/badge/Email-yhun1995%40dgist.ac.kr-informational?logo=gmail)](mailto:yhun1995@dgist.ac.kr)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Young%20Hun%20Chung-blue?logo=linkedin)](https://www.linkedin.com/in/%EC%98%81%ED%9B%88-%EC%A0%95-6542ba328/)

---

## 🔬 Research interests

- **Robust motion control:** disturbance observers, cascade and multi-loop control, ADRC, sliding-mode control
- **Moving-base stabilization:** line-of-sight (LOS) control of gimbals and inertially stabilized platforms (ISP)
- **Geometric control:** attitude control on SO(3) without representation singularities
- **Vehicle and mobile-robot dynamics:** side-slip estimation, lateral stability, wheelchair motion control
- **Stability analysis:** ISS and cascade analysis that gives explicit error bounds

## 📌 Featured projects

| Project | What it shows |
|---|---|
| [**SO(3)-HCS three-axis gimbal LOS stabilization**](https://github.com/yhun1995/so3-hcs-gimbal-los) | Coordinate-compatible dual-layer DOB cascade control. On hardware, **74–90 % lower** LOS error in multi-axis tracking and **43–84 % lower** under vehicle base motion than PID, ADRC and orientation DOB. *Mechatronics*, under review |
| [**DOB-based gimbal stabilization (single and two axis)**](https://github.com/yhun1995/gimbal-dob-stabilization) | Outer-DOB and multisensor dual-layered DOB controllers. Indoor and off-road validation, with Hanwha Defense. *IJCAS 2025 · IJCAS 2024 · ICCAS 2022* |
| [**Three-wheel vehicle side-slip estimation**](https://github.com/yhun1995/three-wheel-sideslip-estimation) | RLS and force-observer estimation of the side-slip angle from on-board sensors, validated with CarSim and field data; started on a sweeping robot for robotic curling. *IEEE INDIN 2020 · IECON 2019* |
| [**Joystick electric wheelchair motion control**](https://doi.org/10.1016/j.mechatronics.2019.03.005) | Locomotion-mode control of an off-the-shelf powered wheelchair without wheel encoders: Hall-sensor and accelerometer fusion with a kinematic Kalman filter, plus a yaw moment observer on a TI C2000 DSP board. On an uneven road, the yaw-rate RMS error fell from 8.56 to 0.85. *Mechatronics 2019* |

## 📄 Publications

1. **Y. H. Chung**, S. Oh, "Coordinate-Compatible SO(3)-Hybrid Coordinate System Cascade Control for Line-of-Sight Stabilization of Moving-Base Three-Axis Gimbals," submitted to *Mechatronics*, 2026 (under review).
2. **Y. H. Chung**, D. Lee, H. Lee, S. Oh, "[Enhanced 2-axis Gimbal Stabilization Control via a Hybrid Coordinate System Approach With Disturbance Observer](https://doi.org/10.1007/s12555-025-0605-5)," *International Journal of Control, Automation and Systems*, vol. 23, no. 11, pp. 3248–3256, 2025. DOI: [10.1007/s12555-025-0605-5](https://doi.org/10.1007/s12555-025-0605-5)
3. Y. K. Yoon, D. H. Lee, **Y. H. Chung**, S. Oh, "[Study on the Development of Yaw Stabilization Control Technique for Heavy Weight 2-axis Gimbal](https://doi.org/10.1007/s12555-023-0916-3)," *International Journal of Control, Automation and Systems*, vol. 22, no. 12, pp. 3673–3683, 2024. DOI: [10.1007/s12555-023-0916-3](https://doi.org/10.1007/s12555-023-0916-3)
4. **Y. H. Chung**, D. Lee, S. Oh, "Base Disturbance Rejection Controller with Outer-DOB of Floating Base Single-axis Gimbal," *2022 22nd International Conference on Control, Automation and Systems (ICCAS)*, Busan, Korea, 2022.
5. **Y. H. Chung**, J. H. Choi, S. Oh, "Side-Slip Angle Estimation and Control Strategy using Steering Moment in Three-wheel Vehicle," *2020 IEEE 18th International Conference on Industrial Informatics (INDIN)*, 2020.
6. J. H. Choi, **Y. Chung**, S. Oh, "[Motion control of joystick interfaced electric wheelchair for improvement of safety and riding comfort](https://doi.org/10.1016/j.mechatronics.2019.03.005)," *Mechatronics*, vol. 59, pp. 104–114, 2019. DOI: [10.1016/j.mechatronics.2019.03.005](https://doi.org/10.1016/j.mechatronics.2019.03.005)
7. J. H. Choi, **Y. Chung**, K. Nam, S. Oh, "[Side-Slip Angle Estimation using One-Caster Steering Moment of the Sweeping Robot for Curling](https://doi.org/10.1109/IECON.2019.8927506)," *IECON 2019 – 45th Annual Conference of the IEEE Industrial Electronics Society*, Lisbon, Portugal, pp. 5419–5424, 2019. DOI: [10.1109/IECON.2019.8927506](https://doi.org/10.1109/IECON.2019.8927506)

## 🛠️ Tools

[![MATLAB](https://img.shields.io/badge/MATLAB%2FSimulink-0076A8?logo=mathworks&logoColor=white)](https://www.mathworks.com/products/simulink.html)
[![Simscape](https://img.shields.io/badge/Simscape%20Multibody-0076A8)](https://www.mathworks.com/products/simscape-multibody.html)
[![LabVIEW](https://img.shields.io/badge/LabVIEW-FFDB00?logoColor=black)](https://www.ni.com/en/shop/labview.html)
[![NI](https://img.shields.io/badge/NI%20myRIO%20%2F%20cRIO-444444)](https://www.ni.com/en/shop/compactrio.html)
[![CarSim](https://img.shields.io/badge/CarSim-2E7D32)](https://www.carsim.com/)
[![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)](https://www.st.com/en/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus.html)
[![TI C2000 DSP](https://img.shields.io/badge/TI%20C2000%20DSP-CC0000?logo=texasinstruments&logoColor=white)](https://www.ti.com/microcontrollers-mcus-processors/c2000-real-time-control-mcus/overview.html)
[![MuJoCo](https://img.shields.io/badge/MuJoCo-4B5563)](https://mujoco.org/)
[![SolidWorks](https://img.shields.io/badge/SolidWorks-D52B1E)](https://www.solidworks.com/)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)](https://www.latex-project.org/)

**Hardware I work with:** BLDC and geared servo motors, incremental encoders, MEMS gyros (ADXRS620), torque sensors, Elmo drives, motion platforms for base-disturbance tests

## 🎓 Education

- **DGIST**, Department of Robotics and Mechatronics Engineering — Integrated M.S./Ph.D. program, Motion Control Lab (2018 – present)
- **Pusan National University** — B.S. in Mechanical Engineering (2014 – 2018)
