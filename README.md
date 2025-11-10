# 🤖 Physical AI: Embodied Intelligence for Microgravity Manipulation

## 📘 Context

As robotics enters environments beyond Earth—low Earth orbit, planetary surfaces, and deep space—autonomous agents must reason, perceive, and act in ways fundamentally different from terrestrial robots. This project explores **Physical AI**: embodied intelligence capable of manipulating objects and navigating dynamic environments in the absence of gravity, external forces, or global references.

Leveraging real-world datasets and open-source simulators from NASA's **Astrobee platform**, this project focuses on building and evaluating intelligent agents that:

- **Perceive** free-floating targets using onboard sensors (vision, IMU)
- **Plan** and **act** to approach, capture, and stabilize objects in microgravity
- **Learn** control policies using reinforcement learning and model-based techniques
- **Bridge** simulation and real data to reduce the sim-to-real gap

All development and evaluation are conducted using open-source tools in a reproducible workflow aimed at publication-quality research.

---

## 🚀 Project Goals

- Train an RL-based embodied agent to capture and stabilize a floating object
- Integrate perception, control, and learning in a zero-gravity environment
- Benchmark success across accuracy, robustness, and safety
- Demonstrate sim-to-real performance using NASA datasets

---

## 📦 Deliverables

- 🧩 Simulation environments (Gazebo/ROS) for microgravity manipulation
- 🧠 RL and planning pipelines (PPO/SAC + world models)
- 🛰️ Visual-inertial perception stack (AprilTag + markerless detection)
- 📊 Metrics, ablations, and sim2real comparisons
- 📄 Technical paper and demo video

---

## 📁 Project Structure

```
physical-ai/
├── sim/                # Gazebo world files, URDFs for targets
├── rl/                 # Training scripts (SAC/PPO with SB3)
├── perception/         # AprilTag, CosyPose, or DOPE-based pipelines
├── dataset/            # Astrobee bag files, preprocessing scripts
├── eval/               # Benchmark scripts, plotting, metrics
├── launch/             # ROS launch files for Gazebo + nodes
└── docs/               # Reports, diagrams, README
```

---

## 🔧 Getting Started

### ✅ Prerequisites
- Ubuntu 20.04
- ROS Noetic
- Gazebo 11
- Python 3.8+
- CUDA-compatible GPU (for perception or vision-based RL)

### 📥 Clone & Setup
```bash
git clone https://github.com/<your-user>/physical-ai.git
cd physical-ai
./scripts/install_dependencies.sh
catkin build
source devel/setup.bash
```

### 🎮 Run Simulation
```bash
roslaunch astrobee sim.launch robot:=bumble world:=iss_world
```

---

## 🧠 RL Training

RL training is done using [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3):
```bash
python rl/train.py --algo sac --env PhysicalAIMicrogravity-v0
```

---

## 📷 Dataset & Perception

Uses the [Astrobee ISS Dataset](https://astrobee-iss-dataset.github.io):
- RGB camera and IMU
- Ground-truth pose for benchmarking

Detection options:
- AprilTags (baseline)
- Markerless methods (DOPE, CosyPose, Detectron2)

---

## 📈 Benchmarks & Metrics

- **Approach success**: reach threshold distance and alignment
- **Capture stability**: angular damping and pose convergence
- **Control effort**: fuel/time cost
- **Perception accuracy**: ATE, RPE, failure under occlusion

---

## 📚 References

- Coltin, B., et al. (2024). *Astrobee ISS Free-Flyer Dataset*. IEEE RA-L.
- Haarnoja, T., et al. (2018). *Soft Actor-Critic*. arXiv:1801.01290.
- NASA Astrobee Docs: https://nasa.github.io/astrobee/

---

## 🛠️ TODO

- [ ] Integrate markerless object detection (DOPE, CosyPose)
- [ ] Model dynamic targets with tumbling motion
- [ ] Sim2real playback interface for Astrobee dataset
- [ ] Publish reproducible training configs and checkpoints

---

## 📄 License

This project is released under the MIT License.
