# Deep RL Pendulum & Low Level Interface

![DQN controlling the physical cart-pendulum](docs/media/pendulum_small.gif)

Reinforcement learning (DQN) on a physical cart-pendulum. A C++ low-level
interface runs the real-time control loop on a Raspberry Pi 4; a PyTorch
agent on a PC trains on the real rig, talking to the Pi over ZeroMQ.

## Layout
- `hardware/lli/` – C++ low-level interface (Raspberry Pi 4): control loop, state estimation, homing, manual drive (`make` to build)
- `hardware/common/` – message protocol shared by the Pi and PC sides
- `hardware/rl/` – PyTorch DQN agent (PC): environment, training/evaluation, ONNX export; trained models in `physical/` (see `hardware/rl/README.md`)
- `hardware/sysid/` – system identification: data collection and fitted cart/pendulum parameters
- `references/` – reference papers
