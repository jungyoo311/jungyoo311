# Jeongmoo (Jung) Yoo

I’m a computer science master’s student at the University of Maryland, College Park, advised by [Ruoshi Liu](https://ruoshiliu.github.io/). I study how robots learn to manipulate objects and how they adapt when their physical capabilities change.

[Website](https://jeongmy.com/) · [CV](https://jeongmy.com/assets/pdf/Jeongmoo_Yoo_RESUME.pdf) · [LinkedIn](https://www.linkedin.com/in/jung-yoo-cse/) · [Email](mailto:jeongmy@umd.edu)

## Robot learning

- [Dex-Rehab](https://github.com/jungyoo311/dex-rehab) — Can a neighboring finger help a robotic hand hold an object when two joints lose motor drive? I explore this question with finger couplers and MuJoCo simulations of the Wuji Hand 2.
- **SGLang** — I reduced Pi0.5 inference latency by 16% on an RTX A6000 with [INT8 quantization](https://github.com/sgl-project/sglang/pull/53481) and built a [closed-loop LIBERO benchmark](https://github.com/sgl-project/sglang/pull/54802) to measure task success.
- [Imitation learning](https://jeongmy.com/projects.html#imitation-learning) — I trained a Diffusion Policy on handheld and teleoperated demonstrations. The Franka Panda placed a cup successfully in 37 of 40 trials.

## Computer vision

- [Visual-inertial odometry](https://github.com/jungyoo311/Visual-Inertial-Odometry) — Built a ROS 2 pipeline around VINS-Fusion with learned feature selection and adaptive non-maximum suppression.
- [Truck safety](https://github.com/jungyoo311/truck_safety) — Developed forward collision warnings and lane boundary detection for commercial vehicles. The system ran at 30 FPS on test videos.
- [Stereo depth estimation](https://github.com/jungyoo311/hands_on_kitti) — Generated depth maps from synchronized KITTI stereo images using OpenCV’s StereoSGBM and ROS 2.
- [Inverse perspective mapping](https://github.com/jungyoo311/Inverse_Perspective_Mapping) — Converted road videos to a bird’s-eye view in real time with OpenCV.
