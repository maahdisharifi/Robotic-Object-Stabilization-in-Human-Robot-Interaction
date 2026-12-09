<!-- TODO: add your name, affiliation and links (website / LinkedIn / Scholar) in the "About" section at the bottom. -->

<h1 align="center">Help now, or wait?</h1>

<p align="center">
  <b>Teaching a robot <i>when</i> to step in and steady an object that a person is holding</b>
</p>

<p align="center">
  <img alt="status: work in progress" src="https://img.shields.io/badge/status-work%20in%20progress-orange">
  <img alt="area: human-robot interaction" src="https://img.shields.io/badge/area-human--robot%20interaction-6f42c1">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="MuJoCo" src="https://img.shields.io/badge/sim-MuJoCo-0b7285">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white">
</p>

<p align="center">
  <a href="media/hero.mp4"><img src="media/hero.gif" width="900" alt="Left: a person holds a pan alone and it tips in their hand. Right: the same situation, but a robot gripper moves in and holds the pan level."></a>
  <br>
  <sub>The same pan and the same weakening grip, twice. <b>Left:</b> the person is on their own and the pan tips in their hand.
  <b>Right:</b> the robot watches, decides to help, and holds the pan level while the person keeps holding it.</sub>
</p>

> [!NOTE]
> **This is an ongoing research project, not a finished system.** This page gives an overview of the idea
> and what I'm building. It does not report results. Everything shown here is in simulation.

---

## The idea

People often hold things that turn out heavier or more awkward than expected: a pan held by its handle,
a long board held near one end, a tool with a heavy head. When the grip starts to give, the object turns in
the hand.

A robot nearby could help, but helping means physically grabbing something a person is holding. Two
things can go wrong:

- **Stepping in too early.** The robot touches people who would have re-gripped on their own.
- **Stepping in too late.** The object is already tipping, and help averts less.

So the interesting question is not only *how* to grasp, but **whether and when** to step in. That decision has
to be made without instructions from the person and without knowing how strong they are or what they intend,
only from what the robot can see.

<p align="center">
  <img src="media/concept.svg" width="900" alt="Diagram: observe (object shape, grip location, in-hand motion) -> estimate (geometry prior, motion evidence) -> decide (wait or help) -> act (approach, grasp, support). Below: two tilt curves that start identically, one where the grip fails and one where the person re-grips.">
</p>

## Why it's hard: at first, every slip looks the same

<p align="center">
  <a href="media/dilemma.mp4"><img src="media/dilemma.gif" width="900" alt="Three simulated people hold the same pan with the same grip: one holds steady, one loses their grip, and one slips and then recovers."></a>
  <br>
  <sub>Three simulated people, the same pan, the same grip. The two slips are aligned to start together. For the
  first moment they are almost indistinguishable; only one person recovers. The robot also needs time to
  arrive, so waiting for certainty has a price.</sub>
</p>

This makes helping an **optimal-stopping problem**. Waiting gathers evidence about whether this particular
person will recover, but every moment of waiting makes eventual help less useful. The robot combines two
sources of information:

- **Geometry as a prior.** From the object's visible shape it estimates the centre of mass and the lever about
  the person's grip. This tells it, before anything moves, how hard the object is to hold.
- **Motion as evidence.** Once the object starts to turn in the hand, the way it moves tells a recovering
  grip apart from a failing one.

## What I'm building

| | |
|---|---|
| 🧍 **Simulated people** | A physics model (MuJoCo) of a hand holding an object. The squeeze scales with the load, and gravity turns the object about the grip toward its centre of mass. Simulated people hold steady, lose their grip slowly, re-grip in time, or tilt their wrist on purpose. |
| 🧱 **Many objects** | Object families built from primitive shapes (bars, boards, sticks, cylinders, cones, mallets, hatchets, pans, T- and L-shapes) with exact mass properties, plus held-out families (hammer, spatula, torch) to check generalization. |
| 🔁 **Counterfactual evaluation** | From each "person alone" recording, the outcome of the robot helping at *any* moment can be computed. A decision policy can then be scored over its whole range of behaviour, from cautious to eager, without re-running the simulation. |
| 🧠 **Learning the decision** | A small sequence model reads the geometry and the recent in-hand motion and estimates whether help will be needed and whether waiting is still worth it. It is compared with simple trigger rules (tilt thresholds, timeouts) of the kind used in the literature. |
| 🤖 **Toward a real robot** | A protocol to take the decision module to a lab robot with tracked objects, so the same logic can be tested with real people. |

<p align="center">
  <a href="media/gallery.mp4"><img src="media/gallery.gif" width="900" alt="A grid of twelve simulated scenes: a hand holds a different object in each (bar, board, stick, cylinder, cone, mallet, hatchet, pan, T-shape, L-shape, hammer, spatula)."></a>
  <br>
  <sub>Some of the object families in simulation, each held by a different simulated person.</sub>
</p>

### Deliberate simplifications

- The robot is abstracted to a floating gripper that follows a planned path. The project studies the
  *decision* (whether and when to help), not arm control or grasp planning.
- The people are a simulated population. Real people will behave differently, which is why real-robot
  trials are part of the plan.

## Where it stands

| Part | Status |
|---|---|
| Simulation of people, objects and robot support | 🛠️ working prototype, still evolving |
| Learning when to help, and comparing against rule-based triggers | 🔬 in progress |
| Write-up | ✍️ in progress |
| Trials on a real robot with real people | 📋 planned |

## Tools

Python · MuJoCo · robosuite · PyTorch · NumPy · OpenCV

The research code is not public yet. This repository is a project overview. All videos are rendered from the
project's simulator.

## About

<!-- TODO: your name, role / lab, and links -->
Questions or ideas? Feel free to reach out.
