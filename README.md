<!-- TODO: add your name and links (website / LinkedIn / Scholar) in the "About" section at the bottom. -->

<h1 align="center">Help now, or wait?</h1>

<p align="center">
  <b>A robot that learns <i>when</i> to step in and <i>where</i> to grasp<br>to steady an object a person is struggling to hold</b>
</p>

<p align="center">
  <img alt="area: human-robot interaction" src="https://img.shields.io/badge/area-human--robot%20interaction-6f42c1">
  <img alt="method: learning + physics" src="https://img.shields.io/badge/method-learning%20%2B%20physics-0b7285">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="MuJoCo" src="https://img.shields.io/badge/sim-MuJoCo-0b7285">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white">
</p>

<p align="center">
  <a href="media/w_help.mp4"><img src="media/w_help.gif" width="960" alt="Three side-by-side simulations of the same person losing grip of a pan. Left: alone, the pan tips to 36 degrees. Middle: a conventional robot waits for a large tilt, grasps the handle, and the pan pivots out of its grasp. Right: our robot moves close at the first slip, takes the rim beyond the centre of mass two seconds earlier, and holds the pan level."></a>
  <br>
  <sub>The same person, the same pan, the same failing grip.
  <b>Left:</b> alone, the pan tips to 36°. <b>Middle:</b> a conventional robot waits for a large tilt, grasps the
  handle, and the pan pivots out of its grasp. <b>Right:</b> our robot gets ready at the first slip, commits two seconds
  earlier, grasps the rim beyond the centre of mass, and holds the pan level.</sub>
</p>

<table align="center">
  <tr>
    <td align="center"><h2>−43 %</h2>time the object spends<br>tipping out of control</td>
    <td align="center"><h2>−61 %</h2>extra effort<br>for the person</td>
    <td align="center"><h2>1,200</h2>unseen simulated people<br>on 120 unseen objects</td>
    <td align="center"><h2>~200k</h2>simulated robot-help<br>outcomes to learn from</td>
  </tr>
</table>

---

## The idea

People often lift things that turn out heavier or more awkward than expected: a pan held by its handle, a board held
near one end, a mallet with a heavy head. When the grip starts to give, the object turns in the hand. Most people
recover on their own. Some cannot.

A robot nearby could help, but helping means **physically grabbing something a person is holding**. So the robot has to
work out, from what it sees alone, three things:

- **whether** this person needs help at all,
- **when** to step in: not so early that it grabs people who were fine, not so late that the object is already falling,
- **where** to grasp an object that keeps moving while the robot is on its way.

## Why it's hard: at first, every slip looks the same

<p align="center">
  <a href="media/dilemma.mp4"><img src="media/dilemma.gif" width="900" alt="Three simulated people hold the same pan with the same grip: one holds steady, one loses their grip, and one slips and then recovers."></a>
  <br>
  <sub>Three simulated people, the same pan, the same grip. The two slips are aligned to start together. For the first
  moment they are almost indistinguishable; only one person recovers.</sub>
</p>

Right when the object starts to slip, it is close to a coin flip whether the person will recover. The motion only gives
the answer away one to two seconds later, and by then a robot standing at a safe distance has barely started moving.
Waiting gathers evidence, but every moment of waiting makes the help arrive later.

## How the robot works

<p align="center">
  <img src="media/system.svg" width="960" alt="Pipeline: 1 watch (tracked object and hand, visible shape), 2 get ready (at the first slip, move close without touching), 3 decide when (a learned value of waiting chooses wait or help), 4 choose where (grasp just beyond the visible centre of mass, fastest to reach), 5 act (take hold and hold level, or back off if the person recovers). Below: evidence that separates failing from recovering grips arrives 1 to 2 seconds after the slip, while a robot at standby needs 2.25 to 3.5 seconds to arrive and a robot that got ready needs 1.25 to 1.5 seconds.">
</p>

- **Get ready without touching.** At the first visible slip the robot moves close to the object, but does not take
  hold. Approaching is far less intrusive than grabbing, and it means that when help is really needed, the robot is
  only a moment away. This lets it afford to wait for the evidence.
- **Learn the value of waiting.** Four times a second, a small neural network reads how the object is moving in the
  hand and what its visible shape looks like. It judges whether this person will need help, and whether waiting a little
  longer is still worth it given how long the robot needs to arrive.
- **Grasp just beyond the centre of mass.** By simulating every candidate grasp at every moment, I found where help
  works best. Neither the closest point to the robot nor the farthest point from the person works best. The best grasp is
  just past the object's centre of mass, as seen from the person's hand, and reached fast. There the robot carries the
  weight with the person instead of twisting against them.

<p align="center">
  <a href="media/w_standdown.mp4"><img src="media/w_standdown.gif" width="860" alt="Two simulations of the same person whose mallet slips and who then re-grips. Left: the conventional robot grabs the mallet anyway. Right: our robot approaches without touching, sees the person recover, and backs off."></a>
  <br>
  <sub>Knowing when <i>not</i> to help. This person recovers on their own. <b>Left:</b> a conventional robot grabs the
  mallet anyway. <b>Right:</b> our robot gets ready, sees the recovery in the motion, and backs off without touching it.</sub>
</p>

## What I built

| | |
|---|---|
| 🧍 **Simulated people** | A MuJoCo model of a human grip: the squeeze scales with the load, and the object turns in the hand when its weight pulls harder than the person can resist. Simulated people hold steady, lose their grip slowly, re-grip in time, or tilt and shake the object on purpose. How strong they are, and what they will do, stays hidden from the robot. |
| 🧱 **Procedural objects** | 13 object families built from primitive shapes (bars, boards, sticks, cylinders, cones, mallets, hatchets, pans, T- and L-shapes, hammers, torches, spatulas), each generated with its own size, mass and hidden internal weight. |
| 🤖 **A robot that physically helps** | A gripper whose grasp can be blocked by the table, pivot or slip on a moving object, or push against the person's hand, with its own reaction time, travel speed and wrist rotation across 5 robot speed profiles. |
| 🔁 **A "what if" engine** | From every recording of a person alone, the simulator replays what would have happened if the robot had helped with *any* grasp at *any* moment: about 200,000 simulated help outcomes. The robot learns from all of them, and any strategy can be scored exactly, from cautious to eager. |
| 🧠 **The decision-maker** | A neural network that estimates the value of waiting from the object's motion and visible shape, combined with the physics-based grasp choice and the get-ready behaviour into one robot that decides, every quarter second, whether to wait, get closer, or take hold. |
| 🎬 **Footage of every decision** | A rendering pipeline that replays any scored case side by side, so every behaviour on this page is exactly what the robot did, not a staged demo. |

## Results at a glance

On 1,200 new simulated people holding 120 objects the robot had never seen, the full robot helps the people who
need it with **43 % less time with the object out of control** and **61 % less extra effort** for the person than a
conventional robot. Both robots touch people who did not need help equally rarely (2–6 %). On three tool families never
seen during development (hammer, torch, spatula), the time out of control still drops by 36 %.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/results_headline_dark.png">
    <img src="media/results_headline_light.png" width="960" alt="Bar charts. How long and how far the object tips: conventional robot is the baseline, ours from standby minus 19 percent, ours getting ready minus 43 percent. Extra effort for the person: minus 57 percent and minus 61 percent.">
  </picture>
</p>

## Object families

<p align="center">
  <a href="media/gallery.mp4"><img src="media/gallery.gif" width="900" alt="A grid of twelve simulated scenes: a hand holds a different object in each (bar, board, stick, cylinder, cone, mallet, hatchet, pan, T-shape, L-shape, hammer, spatula)."></a>
  <br>
  <sub>Some of the object families, each held by a different simulated person.</sub>
</p>

## Tools

Python · MuJoCo · robosuite · PyTorch · scikit-learn · NumPy · OpenCV

Everything shown here is built and run in a physics simulation. All videos are rendered from the project's own
simulator. The research code is not public yet.

## About

Research lab: [taarlab.com](https://taarlab.com/)

Questions or ideas? Feel free to reach out.
