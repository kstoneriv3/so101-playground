# SO-101 Playground

**Can a tabletop robot follow a spoken instruction, recover from a missed grasp, and still finish when its motion is interrupted?**

Put a red foam bar and a blue one on a mat. Say *“Put the blue bar in the tray.”* Restore the same scene and ask for red. Then rotate the bars and narrow the target. A robot that always grabs the easier object can look impressive in a video. This test catches it.

This is a Python project plan for supervised experiments with two SO-101 leader–follower pairs. The [first data exercise](docs/first-lab.md) runs today without a robot. The controller, hardware trials and safety experiments are planned work.

## What the first demo should show

1. A person gives one instruction, confirms the interpreted goal and enables motion. The robot chooses the requested bar, grasps it, lifts it and releases it in the tray.
2. A separate check of the camera image confirms the result. After a clearly empty grasp the robot can look again and try once more. If the scene is ambiguous, it asks for help.
3. In a separate test, a simulated obstacle blocks a planned movement. The system rejects the old plan. After a deliberate reset it looks again and replans from the actual pose, even if the object moved.

The goal is to measure **how much the robot can do after one instruction**. Demonstrations provide supervised training data. During evaluation an operator stays present and out of reach. A run that needs a manual reset counts separately from autonomous completion.

## How the pieces fit

A vision-language-action model (VLA) takes images, a text instruction and a snapshot of the arm's joints, then suggests the next few moves. The task manager decides when to try again or finish. The motion filter checks each move against current conditions.

```mermaid
flowchart LR
    G["Speech or text"] --> T["Task manager"]
    T -->|goal| P["Learned policy"]
    O["Images and measured joints"] --> P
    O --> E["Scene and motion estimator"]
    P -->|proposed targets| F["Predictive filter"]
    E -->|geometry and uncertainty| F
    E -->|outcome| T
    F -->|one checked target| D["Motor interface"]
    D --> A["SO-101 follower"]
    A -->|feedback| O
    F -->|intervention| T
    T -->|enable or cancel| D
```

| Part | First implementation | What to learn |
| --- | --- | --- |
| Task manager | Typed goals, then push-to-talk with [faster-whisper](https://github.com/SYSTRAN/faster-whisper) on CPU. A small Python state machine keeps the goal, deadline and retry count. | Can the system tell if the goal was achieved? |
| Manipulation | [LeRobot](https://huggingface.co/docs/lerobot/so101) and PyTorch. Start with [ACT](https://huggingface.co/docs/lerobot/main/act), a nonverbal imitation policy. Fine-tune [SmolVLA](https://huggingface.co/docs/lerobot/main/smolvla) on paired instructions, then consider [π₀.₅](https://huggingface.co/docs/lerobot/pi05). | Does language change the action when the image stays the same? |
| Scene and motion | A fixed RGB camera, a wrist view, OpenCV and measured joint positions. Add fixed depth sensing for 3D obstacle experiments. | What can the cameras see, how old is that evidence and what remains hidden? |
| Motion checks | A separate CPU process with its own tests. Start with limits and simulated stopping, then [CasADi](https://web.casadi.org/) for predictive optimization. Only the motor interface can write to the follower. | How often does a correction prevent a violation, and what happens to grasp success? |

Keep physical protection independent of the computer. A webcam, a Python process and a hobby servo controller cannot establish that it is safe for a person to enter the workspace. [Read the safety design](docs/safety.md) before any powered trials.

## Build in this order

| Stage | Deliverable | Evidence to move on |
| --- | --- | --- |
| Before delivery | [Compare requested and measured positions](docs/first-lab.md). Open the [SO-101 MuJoCo scene](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Simulation/SO101) and plot the gripper path from measured angles. | A replay with verified joint order, units and zero convention. A synthetic stale frame blocks motion. |
| One arm | Mount one pair and two views. Teach a single repeated pick with the leader, the arm moved by hand. Train ACT to control the follower. | An uncut set of held-out trials with separate counts for missed grasps, drops and placement errors. |
| Language | Mix demonstrations of both colors in matching layouts. Fine-tune a VLA. Test with typed commands before adding voice. | A score for getting **both** instructions right on each layout, plus a video of a failed pair. |
| Dexterity | Vary the angle of a rectangular bar. Align it with a marked slot. Introduce a bounded retry for empty grasps. | Placement angle error, first-attempt success and success after one retry. |
| Interruptions | Compare a simple stop rule with the predictive filter in simulation. Log decisions during supervised demonstrations before enabling corrections. | A synchronized trace of the observation, proposed motion, decision, motion sent and measured outcome. |
| Two arms | Use both leaders to demonstrate lifting a small cloth by opposite corners and laying it flat on a marked rectangle. | Measure corner placement and cloth coverage. First verify a common frame, synchronized observations, and arm-to-arm clearance. |

### Two decisions worth making early

**Use the cameras already available.** Each [assembled kit](https://www.seeedstudio.com/SO-101-Assembled-Kit-Pro-p-6691.html) lists a leader, a follower and a USB camera. Start with a fixed webcam and one kit camera near the gripper. Save the other for a second angle or the other wrist. Confirm the actual mounts, device identities and fields of view on arrival.

**Spend the first training runs on grasp quality.** ACT provides a quick check of demonstrations, camera placement and mechanics. SmolVLA adds language. Move to a larger policy only if it addresses a failure that remains after those checks. The [experiment plan](docs/experiments.md) gives the data split, scoring rules and compute estimates.

## What to publish after the trials

Pair a short uncut video with the complete trial table and one failure analysis. Show the same layout under opposing commands, then show what happened when the filter changed a grasp. Report how many trials required help. That gives another builder enough information to compare a different policy or filter.

### Project notes

- [First Python exercise and measured results](docs/first-lab.md)
- [Data collection, model choices and experiments](docs/experiments.md)
- [Camera geometry, predictive filtering and physical precautions](docs/safety.md)
