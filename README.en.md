# Physical AI with Microduck — Lab notebooks for learners

[![English](https://img.shields.io/badge/lang-English-blue)](README.en.md) [![ภาษาไทย](https://img.shields.io/badge/lang-%E0%B8%A0%E0%B8%B2%E0%B8%A9%E0%B8%B2%E0%B9%84%E0%B8%97%E0%B8%A2-lightgrey)](README.md)

🇹🇭 [อ่านเป็นภาษาไทย](README.md)

Notebooks for the YouTube series *Physical AI with Microduck* (English and Thai audio and subtitles) of the course Introduction to Physical AI, from coordinates, MuJoCo, and PD control to reinforcement learning that trains the Microduck bipedal robot to walk. Every lab has an English notebook; the links below open them.

📖 **Read the lessons online:** https://vru-ai-swu.github.io/physical-ai-with-microduck-students/en/

Each lab with code has two files (a lab with no code, like EP01 Lab 1 in the browser, has one notebook):

- **✏️ Starter** (`.en.student.ipynb`) — most of the code is ready; watch the video and fill in only the `✏️ TODO`s. Each TODO gives the time in the video where that code is explained.
- **✅ Solution** (`.en.ipynb`) — the same code as in the video, ready to run; compare when you get stuck.

## Getting started

1. Click **Open in Colab** for the lab you want (or download the `.ipynb` and open it in Jupyter)
2. Run every cell from top to bottom; the first cell installs the packages the lab needs

The Microduck labs (EP10–EP13) train on a GPU; their notebooks use prepared checkpoints instead.

## EP01 What is Physical AI?

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1 — Drive Microduck in the browser | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep01-what-is-physical-ai/ep01-lab1-browser-sim.en.ipynb) · [file](ep01-what-is-physical-ai/ep01-lab1-browser-sim.en.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep01-what-is-physical-ai/ep01-lab1-browser-sim.en.ipynb) · [file](ep01-what-is-physical-ai/ep01-lab1-browser-sim.en.ipynb) |
| Lab 2 — Python, Git and Colab | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep01-what-is-physical-ai/ep01-lab2-python-git-colab.en.student.ipynb) · [file](ep01-what-is-physical-ai/ep01-lab2-python-git-colab.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep01-what-is-physical-ai/ep01-lab2-python-git-colab.en.ipynb) · [file](ep01-what-is-physical-ai/ep01-lab2-python-git-colab.en.ipynb) |
| Lab 3 — Open Microduck in MuJoCo and watch it fall | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep01-what-is-physical-ai/ep01-lab3-meet-microduck.en.student.ipynb) · [file](ep01-what-is-physical-ai/ep01-lab3-meet-microduck.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep01-what-is-physical-ai/ep01-lab3-meet-microduck.en.ipynb) · [file](ep01-what-is-physical-ai/ep01-lab3-meet-microduck.en.ipynb) |

## EP02 Coordinates and Rotation

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1 — Rotation matrices with NumPy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab1-rotation-numpy.en.student.ipynb) · [file](ep02-coordinates-rotation/ep02-lab1-rotation-numpy.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab1-rotation-numpy.en.ipynb) · [file](ep02-coordinates-rotation/ep02-lab1-rotation-numpy.en.ipynb) |
| Lab 2 — Forward kinematics of a two-joint leg | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab2-forward-kinematics.en.student.ipynb) · [file](ep02-coordinates-rotation/ep02-lab2-forward-kinematics.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab2-forward-kinematics.en.ipynb) · [file](ep02-coordinates-rotation/ep02-lab2-forward-kinematics.en.ipynb) |
| Lab 3 — Workspace: where can the foot reach? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab3-workspace.en.student.ipynb) · [file](ep02-coordinates-rotation/ep02-lab3-workspace.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab3-workspace.en.ipynb) · [file](ep02-coordinates-rotation/ep02-lab3-workspace.en.ipynb) |
| Lab 4 — Read Microduck's IMU quaternion with SciPy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab4-imu-quaternion.en.student.ipynb) · [file](ep02-coordinates-rotation/ep02-lab4-imu-quaternion.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep02-coordinates-rotation/ep02-lab4-imu-quaternion.en.ipynb) · [file](ep02-coordinates-rotation/ep02-lab4-imu-quaternion.en.ipynb) |

## EP03 The Robot's Body and MuJoCo

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1 — MuJoCo basics: MjModel, MjData and stepping | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep03-robot-body-mujoco/ep03-lab1-mujoco-basics.en.student.ipynb) · [file](ep03-robot-body-mujoco/ep03-lab1-mujoco-basics.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep03-robot-body-mujoco/ep03-lab1-mujoco-basics.en.ipynb) · [file](ep03-robot-body-mujoco/ep03-lab1-mujoco-basics.en.ipynb) |
| Lab 2 — Read joint angles and plot them: does the servo keep up? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep03-robot-body-mujoco/ep03-lab2-joint-plot.en.student.ipynb) · [file](ep03-robot-body-mujoco/ep03-lab2-joint-plot.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep03-robot-body-mujoco/ep03-lab2-joint-plot.en.ipynb) · [file](ep03-robot-body-mujoco/ep03-lab2-joint-plot.en.ipynb) |
| Lab 3 — What happens when the timestep grows? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep03-robot-body-mujoco/ep03-lab3-timestep.en.student.ipynb) · [file](ep03-robot-body-mujoco/ep03-lab3-timestep.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep03-robot-body-mujoco/ep03-lab3-timestep.en.ipynb) · [file](ep03-robot-body-mujoco/ep03-lab3-timestep.en.ipynb) |

## EP04 Building a Robot with MJCF

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1 — Write a two-joint leg on the floor in MJCF | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab1-two-joint-leg.en.student.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab1-two-joint-leg.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab1-two-joint-leg.en.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab1-two-joint-leg.en.ipynb) |
| Lab 2 — Change mass and friction and watch what happens | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab2-mass-friction.en.student.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab2-mass-friction.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab2-mass-friction.en.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab2-mass-friction.en.ipynb) |
| Lab 3 — Read Microduck's model in microduck_rl | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab3-read-microduck.en.student.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab3-read-microduck.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab3-read-microduck.en.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab3-read-microduck.en.ipynb) |
| Lab 4 — Build the same leg with MjSpec in Python | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab4-mjspec.en.student.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab4-mjspec.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/physical-ai-with-microduck-students/blob/main/ep04-build-robot-mjcf/ep04-lab4-mjspec.en.ipynb) · [file](ep04-build-robot-mjcf/ep04-lab4-mjspec.en.ipynb) |

## License

Code in the notebooks is under [MIT](LICENSE); everything else (notebook text, the site, and the videos) is under [CC BY-NC-SA 4.0](LICENSE-CONTENT.md). Images of the Microduck robot are rendered from Pollen Robotics' 3D models (CC BY-NC-SA 4.0). Details in [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
