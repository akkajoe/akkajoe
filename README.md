<h1>Hi, I'm Anushcka Joshi</h1>

I work on computer vision and robotics, mostly visual SLAM, 3D reconstruction and light estimation. I'm in Penn State's Integrated B.S./M.S. program in Computer Science and Engineering (Schreyer Honors College), with a second degree in Digital Arts and Media Design. M.S. expected May 2028.

I'm looking for **Summer 2027 internships** in robotics, perception or autonomy.

[Portfolio](https://akkajoe.github.io/PortfolioWebsite2/) · [LinkedIn](https://www.linkedin.com/in/anushcka-joshi) · [Email](mailto:anushckajoshi@gmail.com)

---

### Research

**Low-light visual SLAM for UAVs** · M.S. Honors thesis · [ThesisPSU_Joshi](https://github.com/akkajoe/ThesisPSU_Joshi)
Drones that navigate with a camera lose track of where they are in the dark. Standard image enhancers make frames look brighter, but I found they can make tracking worse, sometimes breaking it completely. I'm building a small enhancer trained to keep the details tracking depends on. In early tests on a sequence it never saw during training, it tracked more accurately than a widely used enhancer.
`PyTorch` `ORB-SLAM3` `OpenCV` `C++`

**Quantifying lighting consistency in Impressionist painting** · First author, *Computational Humanities Research* (Cambridge University Press, 2026) · [paper](https://www.cambridge.org/core/journals/computational-humanities-research/article/quantifying-lighting-consistency-in-impressionist-painting/9B297BDC8BE0949D9AF29585609EF3A3) · [code](https://github.com/akkajoe/impressionist-lighting) · [interactive site](https://akkajoe.github.io/lightVisualization/)
Generated HDR lighting maps for 1,394 paintings with a diffusion-based pipeline on the Bridges-2 HPC cluster, then compared lighting patterns across 12 Impressionist artists. James Z. Wang Research Group.
`Python` `diffusion models` `RANSAC` `SLURM`

**DeliverC** · Co-author, SIGCSE TS 2026 · with Dr. Suman Saha · [paper](https://dl.acm.org/doi/10.1145/3770762.3772509)
A web-deployed educational game for pointer and memory tasks in C. I built the backend LLM response handling and the analytics pipeline for measuring student learning. 76% of the 500+ CMPSC 311 students who used it reported higher confidence and motivation.

### Experience

**Robotics and Autonomy Intern, NewSpace Research and Technologies** · Bengaluru, Summer 2026
Built LiDAR-based autonomous self-docking for an indoor differential-drive robot in ROS 2: dock detection, approach, alignment and final docking, integrated with the navigation stack and tested in simulation with a Dockerized workflow.
`ROS 2` `LiDAR` `Docker` `Linux`

**Undergraduate Research Assistant, James Z. Wang Research Group** · Sep 2024 – Oct 2026
Computer vision for art history: estimating light direction in Impressionist paintings, which led to the CHR paper above.

**Photographer, Penn State Campus Recreation** · Nov 2025 – May 2026
Shot and edited photo sets of campus events, sports and student life for marketing and social media.

### Projects

**Automated 3D scanning rig for Seco Tools** · Capstone, winner of the Penn State Capstone Senior Design Showcase
I led the reconstruction side: a hands-off photogrammetry pipeline that goes from turntable captures (64MP Arducam on a Raspberry Pi) to a cleaned mesh of each cutting tool's fluted region. *(Private sponsor repo.)*
`COLMAP` `Meshroom` `Raspberry Pi` `Python`

**[Offline AR viewer](https://akkajoe.github.io/PortfolioWebsite2/#work)** · CMPEN 454 Computer Vision, Honors Option
Places a virtual 3D box on a real tabletop in photos. COLMAP recovers the camera poses and a sparse point cloud, my own RANSAC fit finds the ground plane, and each box corner is transformed with that image's intrinsics and extrinsics so the box stays fixed on the plane from every viewpoint.
`MATLAB` `COLMAP` `RANSAC` `multi-view geometry`

**CONTACT** · Interactive installation game with Prof. Andrew Hieronymi (School of Visual Arts)
Programmed the rule-based agent behavior for a microbiome simulation game exhibited at ACM C&C 2026. Now replacing it with neuroevolved agents.

**[LightSteps](https://github.com/akkajoe/LightSteps2)** · Interactive projection piece
Tracks multiple people in real time by height-segmenting Kinect v2 depth data, with a RANSAC homography aligning the depth input to the projector.
`Processing` `Kinect v2`

**Accessible microwave panel** · Assistive Technology Club, Software Lead
An overlay that sits on a microwave's controls, presses the real buttons mechanically and gives audio feedback for visually impaired users. I implemented the core microwave logic and the clock display with audio output, on an ESP32 in C++. *(Private repo.)*

### Leadership

**Director, Penn State Girls Who Code** (Association of Women in Computing)
Relaunched the 2026–27 program and designed its Python curriculum after two years teaching Python to 40+ middle and high school girls.

### Tools

`Python` `C` `C++` `C#` `Java` `JavaScript` `PyTorch` `OpenCV` `NumPy` `scikit-learn` `ROS 2` `CUDA` `COLMAP` `Docker` `CMake` `Git` `Linux` `Unity`
