<p align="center">
  <img src="assets/banner.svg" alt="Mohnish Murugan · Robotics & Aerospace · IIT Madras ’27" width="100%">
</p>

<p align="center">
  <a href="https://mohnish-murugan.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-mohnish--murugan.vercel.app-3ddbc4?style=flat-square&labelColor=0a1628"></a>
  <a href="https://www.linkedin.com/in/mohnish-murugan-04887a248/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Mohnish%20Murugan-3ddbc4?style=flat-square&labelColor=0a1628&logo=linkedin&logoColor=white"></a>
  <a href="mailto:mp.mohnish@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-mp.mohnish%40gmail.com-3ddbc4?style=flat-square&labelColor=0a1628&logo=gmail&logoColor=white"></a>
</p>

I study aerospace engineering at IIT Madras and work on robots and things that fly: control, state estimation and reinforcement learning.

Most of my projects follow the same pattern. I write the method from scratch, run it against the standard alternatives under identical conditions, and report what actually happened, including where my approach loses.

**Now:** forecasting ship motion from stereo-reconstructed sea surfaces, for landing drones on moving decks<br>
**Learning:** sequence models and physics-informed ML for short-horizon forecasting

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohnishM21/motion-planning-cpp">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/MohnishM21/motion-planning-cpp/raw/main/results/figures/flight_dark.gif">
          <img src="https://github.com/MohnishM21/motion-planning-cpp/raw/main/results/figures/flight_light.gif" alt="A quadrotor flies a minimum-snap trajectory through a warehouse" width="100%">
        </picture>
      </a>
      <h3><a href="https://github.com/MohnishM21/motion-planning-cpp">Motion planning in C++</a></h3>
      A*, JPS, Theta* and RRT* written from scratch, exact on all 980,110 Moving AI benchmark queries. Search wins in 2D and sampling wins in 3D; a minimum-snap path through a warehouse is flown under a 3&nbsp;m/s limit with 3.4&nbsp;cm RMS tracking error.
      <br><br><code>C++17</code> <code>A*</code> <code>RRT*</code> <code>minimum snap</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohnishM21/drone-detection-tracking">
        <img src="https://github.com/MohnishM21/drone-detection-tracking/raw/main/results/figures/tracking.gif" alt="Tracked drones, a bird and a helicopter in visible and infrared clips" width="100%">
      </a>
      <h3><a href="https://github.com/MohnishM21/drone-detection-tracking">Drone detection and tracking</a></h3>
      Faster R-CNN and a tracker written from scratch, on 650 real visible and infrared clips. A random split scores 0.94 mAP50 but held-out sessions only 0.57; tracking cuts false drone alarms from 15 clips to 4. Written up as a <a href="https://github.com/MohnishM21/drone-detection-tracking/blob/main/paper/paper.pdf">six-page paper</a>.
      <br><br><code>PyTorch</code> <code>Faster R-CNN</code> <code>tracking</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohnishM21/quadrotor-control-benchmark">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/MohnishM21/quadrotor-control-benchmark/raw/main/results/figures/long_step_dark.gif">
          <img src="https://github.com/MohnishM21/quadrotor-control-benchmark/raw/main/results/figures/long_step_light.gif" alt="Quadrotor 3 m step: LQR crashes, PID, geometric and MPC arrive" width="100%">
        </picture>
      </a>
      <h3><a href="https://github.com/MohnishM21/quadrotor-control-benchmark">Quadrotor control benchmark</a></h3>
      PID, LQR, geometric and MPC controllers written from scratch and flown through 11 identical scenarios. On a 3&nbsp;m step, LQR tilts past 150° and crashes; MPC with the same model and a 60° tilt limit gets there.
      <br><br><code>Python</code> <code>NumPy</code> <code>control</code> <code>MPC</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohnishM21/quadrotor-rl-vs-classical">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/MohnishM21/quadrotor-rl-vs-classical/raw/main/results/figures/flip_recovery_dark.gif">
          <img src="https://github.com/MohnishM21/quadrotor-rl-vs-classical/raw/main/results/figures/flip_recovery_light.gif" alt="Recovery from 170 degrees of roll" width="100%">
        </picture>
      </a>
      <h3><a href="https://github.com/MohnishM21/quadrotor-rl-vs-classical">RL vs classical control</a></h3>
      A PPO policy that commands rotor thrusts directly, trained on a GPU port of the benchmark. It recovers from 170° of roll in 0.2&nbsp;s, but its figure-8 error is 11.5&nbsp;cm against 0.03&nbsp;cm for the geometric controller.
      <br><br><code>PyTorch</code> <code>PPO</code> <code>domain randomization</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohnishM21/slam-from-scratch">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/MohnishM21/slam-from-scratch/raw/main/results/figures/mit_iterations_dark.gif">
          <img src="https://github.com/MohnishM21/slam-from-scratch/raw/main/results/figures/mit_iterations_light.gif" alt="Gauss-Newton on the MIT Killian Court pose graph" width="100%">
        </picture>
      </a>
      <h3><a href="https://github.com/MohnishM21/slam-from-scratch">SLAM from scratch</a></h3>
      EKF-SLAM and sparse graph SLAM in NumPy/SciPy with no SLAM library, run on five real robots and three pose-graph benchmarks. With chordal initialization, MIT Killian Court converges to a 19× lower cost in 6 iterations.
      <br><br><code>NumPy</code> <code>SciPy</code> <code>EKF</code> <code>pose graphs</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohnishM21/uas-adversarial-patch">
        <img src="https://github.com/MohnishM21/uas-adversarial-patch/raw/main/figures/patch_evolution.png" alt="The adversarial patch from epoch 1 to epoch 30" width="100%">
      </a>
      <h3><a href="https://github.com/MohnishM21/uas-adversarial-patch">Adversarial patch vs drone detection</a></h3>
      One printed patch, optimized with Expectation over Transformation, covering about 9% of an object cuts YOLOv8s mAP@0.5 from 0.62 to 0.13. A same-size noise patch only reaches 0.38, so the pattern is doing the damage.
      <br><br><code>YOLOv8</code> <code>PyTorch</code> <code>EOT</code>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/MohnishM21/tiny-vla">
        <img src="https://github.com/MohnishM21/tiny-vla/raw/main/figures/rollouts.gif" alt="The trained policy completing four test instructions: pick up an unseen object, put it in a tray, place a cylinder next to a bar, and stack a bar in an unseen corner of the table" width="100%">
      </a>
      <h3><a href="https://github.com/MohnishM21/tiny-vla">TinyVLA: a vision-language-action policy from scratch</a></h3>
      A 6.4M-parameter transformer that reads an instruction, looks through two cameras and moves a robot arm, trained with no pretrained weights on 6,000 scripted demonstrations in a MuJoCo tabletop. It completes 93–98% of test episodes on every split, including unseen objects, new wording and a corner of the table it never saw. Two fixes got it there: a pointing head that grounds which object the instruction names, and sampling discrete action tokens, which takes the same network from 58% to 96%.
      <br><br><code>PyTorch</code> <code>MuJoCo</code> <code>transformers</code> <code>imitation learning</code>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/MohnishM21/spacecraft-attitude-gnc">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/MohnishM21/spacecraft-attitude-gnc/raw/main/figures/budget_dark.png">
          <img src="https://github.com/MohnishM21/spacecraft-attitude-gnc/raw/main/figures/budget_light.png" alt="Pointing budget: Monte Carlo against the linear covariance model for each error source, and filter knowledge per axis" width="100%">
        </picture>
      </a>
      <h3><a href="https://github.com/MohnishM21/spacecraft-attitude-gnc">Spacecraft attitude GNC</a></h3>
      Attitude determination and control for a 12U satellite in a 500&nbsp;km sun-synchronous orbit: MEKF and USQUE filters, eigenaxis slews on four reaction wheels, B-dot detumbling and magnetic momentum dumping. Every analytic design tool is checked against Monte Carlo. The linear covariance model predicts pointing to within 1% (18.43″ against 18.46″), and 98% of that error turns out to be gyro noise, not filter knowledge.
      <br><br><code>Python</code> <code>MEKF</code> <code>UKF</code> <code>Monte Carlo</code>
    </td>
  </tr>
</table>

## Current research

### Seeing the waves before they hit: ship-motion forecasting for drone landing

A drone landing on a ship needs a calm window in the deck's heave, roll and pitch. I'm working on predicting that motion 0.5–3&nbsp;s ahead by combining the ship's IMU history with the sea surface around it, reconstructed from a ship-mounted stereo camera pair using [WASS](https://github.com/fbergama/wass).

- **Ran the full stereo pipeline** and showed why the real-time variant (WASSfast) can't be used here: it assumes a fixed camera-to-sea geometry, which a moving hull breaks.
- **The reconstructed waves obey wave physics.** 85.7% of the spectral energy lies on the deep-water dispersion relation. With no fitting, linear theory predicts the measured lags between probe points to a median of 0.29&nbsp;s.
- **Found and fixed a silent bug.** One missing sample made the lag analysis return the −2.00&nbsp;s window edge without warning. The fixed version recovers a known 0.60&nbsp;s shift (correlation 0.955) with 10% of the data missing.
- **Built WASS Studio**, a single page with the results so far, a task runner with a live terminal for every model, and a teammate's 3D wave viewer.

<sub>Code is private while the work is in progress.</sub>

## More projects

| Project | What it is |
|---|---|
| [pursuit-evasion-drone-sim](https://github.com/MohnishM21/pursuit-evasion-drone-sim) | Slower drones chasing one faster drone: a proven escape condition held in all 24,576 simulated games, then PPO self-play, where the learned evader escapes 92–99.5% of starts the theory calls caught, by turning |
| [ros2-planar-arm-control](https://github.com/MohnishM21/ros2-planar-arm-control) | ROS 2 Jazzy controller for a 3-DoF arm: quintic trajectories, position/velocity/effort modes, a pick-and-place action and a PyQt telemetry GUI |
| [sookshma-gnc-ros2](https://github.com/MohnishM21/sookshma-gnc-ros2) | Team project: a ROS 2 GNC stack for a 1 m model boat, with an EKF fusing IMU and UWB with the vessel model, integral LOS guidance and a PD rudder autopilot |
| [asteroid-landing-guidance-smc](https://github.com/MohnishM21/asteroid-landing-guidance-smc) | MATLAB sliding-mode guidance for soft landing on asteroids, extended with thrust limits into a fuel-aware law |
| [hippoir](https://github.com/MohnishM21/hippoir) | A retrieval benchmark for finding personal stories by meaning, built from Hippocorpus, with six baselines and a pre-registered protocol |
| [RL-Missile-Guidance](https://github.com/MohnishM21/RL-Missile-Guidance) | PPO agents that learn to dodge an interceptor and reach a target in a custom flight-dynamics environment, flat and hierarchical (H-PPO) |
| [Mohnish in Orbit](https://mohnish-murugan.vercel.app) | My portfolio as a 3D orbit you fly through by drone or jet, where each stop holds my work, research, trips or photography |

## Toolbox

<table>
  <tr><td><b>Languages</b></td><td><img alt="Python" src="https://img.shields.io/badge/Python-0a1628?style=flat-square&logo=python&logoColor=3ddbc4"> <img alt="MATLAB" src="https://img.shields.io/badge/MATLAB-0a1628?style=flat-square&logo=mathworks&logoColor=3ddbc4"> <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-0a1628?style=flat-square&logo=cplusplus&logoColor=3ddbc4"></td></tr>
  <tr><td><b>ML and RL</b></td><td><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-0a1628?style=flat-square&logo=pytorch&logoColor=3ddbc4"> <img alt="Stable-Baselines3" src="https://img.shields.io/badge/Stable--Baselines3-0a1628?style=flat-square&logo=pytorch&logoColor=3ddbc4"> <img alt="Gymnasium" src="https://img.shields.io/badge/Gymnasium-0a1628?style=flat-square&logo=openaigym&logoColor=3ddbc4"> <img alt="YOLOv8" src="https://img.shields.io/badge/YOLOv8-0a1628?style=flat-square&logo=ultralytics&logoColor=3ddbc4"></td></tr>
  <tr><td><b>Robotics and estimation</b></td><td><img alt="ROS 2" src="https://img.shields.io/badge/ROS%202-0a1628?style=flat-square&logo=ros&logoColor=3ddbc4"> <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-0a1628?style=flat-square&logoColor=3ddbc4"> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-0a1628?style=flat-square&logo=numpy&logoColor=3ddbc4"> <img alt="SciPy" src="https://img.shields.io/badge/SciPy-0a1628?style=flat-square&logo=scipy&logoColor=3ddbc4"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-0a1628?style=flat-square&logo=opencv&logoColor=3ddbc4"></td></tr>
  <tr><td><b>Tools</b></td><td><img alt="Linux" src="https://img.shields.io/badge/Linux-0a1628?style=flat-square&logo=linux&logoColor=3ddbc4"> <img alt="Docker" src="https://img.shields.io/badge/Docker-0a1628?style=flat-square&logo=docker&logoColor=3ddbc4"> <img alt="Git" src="https://img.shields.io/badge/Git-0a1628?style=flat-square&logo=git&logoColor=3ddbc4"> <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-0a1628?style=flat-square&logo=latex&logoColor=3ddbc4"></td></tr>
</table>

<p align="center">
  <img alt="Languages across my public repos" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MohnishM21&layout=compact&langs_count=6&hide=jupyter%20notebook,cmake,html,css,cython,c,javascript&bg_color=0a1628&title_color=3ddbc4&icon_color=3ddbc4&text_color=c9d6e8&hide_border=true&card_width=420&custom_title=Languages%20across%20my%20public%20repos">
</p>

<sub>More about me, including research, trips and photography: <a href="https://mohnish-murugan.vercel.app">mohnish-murugan.vercel.app</a></sub>
