# Experiments · From one grasp to a two-arm skill

The main question is how reliably the robot can finish a task after a single instruction. Separate three capabilities so a failure has a useful explanation.

- **Manipulation.** Can it grasp, carry, orient and release a bar?
- **Language.** Does changing just the requested color change which bar it moves?
- **Recovery.** After a miss or interruption, can it use fresh observations to finish?

The trial counts and tolerances below are proposed starting points. Fix them before testing. A small trial can reveal bugs. Use new layouts and repeat on another day before claiming that a skill generalizes.

## 1 · Teach one reliable movement

A policy is a model that chooses actions from observations. Start with one leader–follower pair. Follow [LeRobot's SO-101 setup](https://huggingface.co/docs/lerobot/so101) and the [physical precautions](safety.md). Put one soft rectangular bar on a high-contrast mat with a wide, shallow tray. Test by hand that the jaw can grasp the bar and that the target orientation is reachable. The SO-101 has five arm joints and a gripper. Some arbitrary combinations of tool position and orientation are unreachable.

Use a fixed overview for the whole scene and a wrist image for the last few centimetres. Collect five short demonstration episodes. Inspect both video streams against the measured joints and the operator's targets before recording more. Keep home recordings local. For the [LeRobot recording CLI](https://huggingface.co/docs/lerobot/main/il_robots), set `--dataset.push_to_hub=False` and check upload settings separately for training and logging.

Record about 50 good demonstrations spread across five starts. Use consistent approach and release motions. Save failures separately for diagnosis. Hold out entire start layouts and a later recording session for evaluation. Never split adjacent frames between training and testing.

Train [Action Chunking with Transformers (ACT)](https://huggingface.co/docs/lerobot/main/act) on images and measured joints. A chunk is a short sequence of future targets. Test the first policy on 20 unseen starts with the same task. If it repeatedly misses at the same edge of the mat, inspect reach, visibility and examples from that region before changing models.

## 2 · Make language necessary

Leave both bars in view. For each training layout demonstrate both goals, restoring the objects between runs. Randomize side and angle so color cannot be inferred from location. Start with 25 layouts × 2 colors × 2 repeats = 100 episodes. Preserve the exact intended instruction with each demonstration. [SmolVLA's training guide](https://huggingface.co/docs/lerobot/main/smolvla) suggests around 50 episodes for a simple task. Multiple variations may need more.

Fine-tune `lerobot/smolvla_base` (450 million parameters) with the two images, joint state and text. Keep camera names, order and preprocessing identical during deployment. Compare on **20 new layouts, each run twice**, once per color. Randomize command order, restore the scene using mat markings and save the starting images. Hold the model fixed.

| Comparison | What it isolates |
| --- | --- |
| Same scene, opposite typed requests | Whether text controls object selection. This is the idea behind [recent language-grounding experiments](https://arxiv.org/abs/2610.06235). |
| Same trained policy with one constant instruction | How often a visual preference can explain a successful pick. |
| Overview alone versus overview plus wrist | Whether the close view reduces failed grasps. Retrain each version on the same episodes. |
| Typed versus spoken requests | Speech and parsing errors. Log the transcript and accepted goal separately. |

The single-object ACT trial is a mechanical baseline. For a like-for-like two-color system comparison, train two separate ACT policies on their respective demonstrations and route the parsed color to the corresponding policy. Report this routing explicitly.

Start voice control with push-to-talk, [faster-whisper](https://github.com/SYSTRAN/faster-whisper) on CPU and an allowed set of objects and destinations. Ask for clarification on ambiguity. Require explicit enable before starting motion. Evaluate new wording separately. A parser that rewrites every phrase to the same training sentence can hide a language failure.

## 3 · Close the loop and score it

After each short movement observe the scene again. Use an independent OpenCV check for color, the tray boundary and the bar's long axis. Score after release with the gripper clear. If a bar is hidden, record “unknown” and request help. Audit the result against saved video.

- **Clear miss.** Both bars are visible where expected, the gripper is empty and the workspace checks are valid. Reobserve and allow one new attempt within the original deadline. Include recovery examples in training before enabling this behavior.
- **Uncertain grasp, dropped object, repeated miss or timeout.** End the attempt under the tested stop procedure and request assistance. Start with a 30-second task budget after enabling motion, including result verification.
- **Safety trip.** Latch the stop, discard old actions and require deliberate human reset. Score any subsequent completion as assisted. [Recovery after interruption](safety.md) is its own experiment.

| Score | Definition |
| --- | --- |
| First-attempt success | Correct bar fully inside the tray for two seconds after release, other bar left on the mat, within budget and without retry or intervention. Divide by all started trials. |
| Autonomous completion | Same outcome with at most one automatic retry and no operator help after enable. Include stops and timeouts in the denominator. |
| Paired success | Both opposite commands succeeded autonomously on the restored scene. Report the count out of 20 layouts. |
| Dexterity | In the next task use a marked rectangular target. Report the smallest angle between bar and target axes modulo 180° after release. Report the median over placed bars and the number of missing placements. Score success separately with a proposed 15° tolerance. |
| Recovery | Report automatic recoveries per confirmed empty grasp separately from successful replans per manually reset interruption. Record task time and every reason for help. |

Keep a failure label for each trial, including wrong object, missed grasp, dropped bar, misalignment, timeout, perception failure and protective intervention. For longer instructions such as *“Pack both bars, blue first”*, chain verified single picks, stop at the first unresolved step and score the whole sequence. A 90% chance per step gives only 59% over five independent steps. Actual step outcomes can be correlated, so measure the complete sequence.

## 4 · Decide when to scale up

| Candidate | Local feasibility on a 32 GB NVIDIA GPU |
| --- | --- |
| ACT | Straightforward starting point. LeRobot estimates roughly 2–6 GB for this training class. |
| SmolVLA | First language model to fine-tune locally. LeRobot estimates roughly 10–16 GB at batch size eight with AdamW. |
| π₀.₅ | Try inference and a small adapter training run if selection or transfer remains weak. Check the robot action mapping, camera order, normalization and tokenizer access first. |

The [LeRobot estimates](https://huggingface.co/docs/lerobot/hardware_guide) depend on implementation and batch size. Physical Intelligence's [openpi](https://github.com/Physical-Intelligence/openpi#requirements) lists over 8 GB for inference, over 22.5 GB for low-rank adaptation (LoRA) and over 70 GB for full fine-tuning. Its [PyTorch implementation](https://github.com/Physical-Intelligence/openpi#pytorch-support) lists LoRA training as unsupported. Use the JAX path for that estimate or verify a specific [LeRobot π₀.₅ recipe](https://huggingface.co/docs/lerobot/pi05) separately. A model fitting in memory says little about response time on a busy computer.

Keep training separate from robot operation. With motors disconnected, replay two streams under inference load. Log peak GPU memory, exposure-to-command age, worst control interval and deadline misses. The filter must reject stale work even when a GPU call stalls.

## 5 · Use the second pair

First test the second follower on the same single-arm skill using its own calibration. Measure how much performance changes when the camera and hardware change. Then mount both bases in a common measured frame, use one overview and two wrist cameras, and record simultaneous demonstrations with both leaders. Verify stable device identities, timestamps and USB throughput first.

Start with a small cloth laid flat. Give each arm its own corner and work region. Lift together, move a short distance and lay the cloth over a marked rectangle. Measure the fraction of the rectangle covered and both corner errors in millimetres. Test arm-to-arm clearance and loss of one stream in simulation. Keep the cloth slack during initial trials to limit tension. Stop both arms on a fault.

[Back to the plan](../README.md) · [Safety design](safety.md)
