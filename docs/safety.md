# Safety design · Can the arm still stop?

Consider a grasp with the gripper far from an obstacle and the elbow swinging toward it. A distance check at the gripper would pass. A useful filter must account for every moving link, the object it carries and the motion that will still occur after a stop request.

**This is a research design for a physically separated, supervised bench.** A constraint enforced inside a model only holds under the assumptions of that model. Neither the model nor a consumer camera provides verified human protection.

## Physical precautions come first

Secure the bases and keep people and pets outside the full reach and drop area with a physical barrier. Keep the leaders outside this area. Use light, soft objects, low speeds and a clear bench. Verify the supplied power hardware against the labels and manufacturer guidance.

Before autonomous operation, arrange an accessible independent hardware means of stopping motion suitable for the setup. Evaluate the effects of power loss with the arm supported and the drop zone clear. Removing torque can let a joint fall or release a load. Silence on USB may leave the last position target active. Determine the actual behavior of each fault and stop mode under controlled, isolated conditions before relying on it. Speech, a keyboard shortcut and a software watchdog all depend on parts of the system that can fail.

Keep people out of live intrusion tests. Use simulated motion, recorded data and, later, a soft surrogate moved by a fixture from outside the barrier. Isolate energy and secure the arm before reaching in to reset objects. [OSHA's industrial robotics overview](https://www.osha.gov/otm/section-4-safety-hazards/chapter-4) explains safeguarding principles. A home prototype does not establish compliance with an industrial safety standard.

## A small world model

Use a fixed table coordinate system. Every measurement needs a capture time, a coordinate frame, an uncertainty estimate and an expiry time. Use a shared monotonic clock or measure clock offsets. A Python prototype can use NumPy for transforms, OpenCV for images and Open3D for point clouds.

| Question | First method | Important failure mode |
| --- | --- | --- |
| Where are the bars and tray? | Calibrate the fixed camera with a printed board, measure its pose relative to the base and verify known points. Use OpenCV contours for the bars. | A table-plane mapping is valid only at that plane. Height creates position bias. A raised hand cannot be located this way. |
| Where is the robot? | Convert measured joint angles into link poses using the [SO-101 robot model](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Simulation/SO101). Approximate each link by a cylinder with rounded ends, called a capsule. Include the gripper, camera mount and carried object. | Backlash, flex, an incorrect zero or an unmodelled payload changes actual reach. Compare predictions to independent measurements. |
| Where could an obstacle be? | For 3D experiments, mount a fixed RGB-D camera that returns color and depth. Project valid depth pixels into the base frame, model the table explicitly and track unexpected occupied regions. | Reflective surfaces, self-occlusion and missing depth leave unknown space. Conservative robot masking must preserve nearby obstacles. |
| Where could it move? | Track clusters across frames, estimate velocity and expand their possible future region with uncertainty and a bound on approach speed. | A filtered velocity can lag a fast movement. During a dropout grow the region, then stop if the required view or bound is lost. |

For a rigid object, pose means position and orientation. For an arm reaching into view, distance to a conservatively enlarged occupied volume is often more useful than a perfect skeleton. A hand detector can label an obstacle for diagnostics. Treat unexplained occupancy as relevant even if the detector sees no hand.

The wrist camera moves. Using it for triangulation requires calibrated camera poses at exposure time, synchronization, correspondences and an unobstructed view. A fixed depth sensor is a simpler first test of metric separation. If buying later, compare the nearest working point and coverage with the [D435's published ideal range of 0.3–3 m](https://store.realsenseai.com/buy-realsense-depth-camera-d435.html). Check coverage with the arm raised as well as lowered. This is a research sensor.

A fixed bench needs no simultaneous localization and mapping (SLAM) at first. Save dense reconstruction and learned segmentation for better object descriptions if color fails. For reference data, use simulation states, a measured grid, known-height blocks and a surrogate on a marked track with independent timing. Compare the estimated closest surface with those references. A second estimate from the same images cannot independently validate depth. See [OpenCV pose estimation](https://docs.opencv.org/4.13.0/d5/d1f/calib3d_solvePnP.html).

## Where the predictive filter fits

This design draws on Wabersich and Zeilinger's [linear model predictive safety certification](https://arxiv.org/abs/1803.08552) and [nonlinear predictive safety filter](https://arxiv.org/abs/1812.05506). The central question is whether taking the proposed action still leaves a feasible backup trajectory to a set of states where a known controller can maintain the constraints.

For an SO-101, start with the [position-target interface](https://github.com/huggingface/lerobot/blob/main/src/lerobot/robots/so_follower/so_follower.py). Forward kinematics maps measured joint angles to each link's pose. Inverse kinematics solves the opposite problem and becomes useful if a policy specifies a desired tool pose. A joint-target policy can bypass that step. Predictive filtering additionally needs a model of how the physical arm follows commands.

1. **Identify the response.** From isolated tests log measured angle, estimated velocity, queued and sent targets, command delay and tracking error. Fit a simple delayed, speed-limited joint response. Validate on held-out poses, directions, loads and speeds. Keep the gripper in separate units. Treat unmeasured regimes as unsupported.
2. **Start with a stopping test.** Simulate the next proposed command followed by the tested stop behavior. Check swept volumes between samples, joint and speed limits, table, fixtures and self-collision. Include response uncertainty. Reject proposals without a feasible stop. This provides a baseline before optimization.
3. **Add predictive correction.** With [CasADi](https://web.casadi.org/docs/), minimize the deviation of the first target from the proposed one, with a small penalty for abrupt changes. Enforce the response model, limits, whole-arm clearances and a final state from which the backup controller can keep the arm within bounds. Test a stationary, supported fallback in a fixed scene first. A moving intruder can invalidate a previously feasible path and can reach an already stopped robot.
4. **Execute one checked step.** Check solver status, residuals, timing and fresh measurements before dispatch. Recompute from actual feedback. If a correction changes the predicted state materially, discard the rest of the policy chunk and ask for a new one. Never soften a clearance constraint to improve task completion.

### A separation budget to test in simulation

A useful starting calculation, adapted from [NIST's analysis of speed and separation monitoring](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=914783), is

```text
required gap = obstacle approach speed bound × (reaction time + braking time)
             + robot approach speed bound × reaction time
             + robot travel while braking
             + uncertainty and intrusion allowances
```

Use metres and seconds. Compare this with the nearest surface separation at the observation time, accounting for every link. Reaction time runs from sensing through exposure age, processing, queuing, communication and actuator response until braking starts. Braking time and travel run from there to rest. Measure them over pose, speed and payload. Include sensing blind intervals and clock error. Use conservative bounds and avoid counting the same motion twice if the prediction already includes it.

A 100 ms delay at a **hypothetical** 1 m/s closing speed consumes 10 cm before braking even starts. That example illustrates sensitivity to delay. It provides no deployment threshold. A measured 99th percentile is useful for diagnosis and cannot bound the worst case. If a defensible margin exceeds the workspace, keep that experiment in simulation.

## Keep the motor boundary small

Design the filter as a separately tested Python package and process with no dependency on the VLA or speech model. Give only the motor interface permission to open the follower port. It must check expiry and sequence numbers before each command. Run the same checks for teleoperation, playback and learned actions.

| Message | Minimum contents |
| --- | --- |
| Observation | Capture times, calibrated joint state, frame IDs, obstacle geometry, confidence bounds and calibration version |
| Proposal | Observation ID, goal ID, generation time, expiry, ordered joint targets in radians and gripper opening in percent |
| Decision | Allow, modify or stop, reason, single approved command if applicable, validity deadline and predicted minimum clearance |
| Feedback | Sent target after any limiting, send time, measured state, motion status and verified task outcome |

A missing heartbeat, stale scene, invalid state, solver timeout or infeasibility blocks new policy motion. Invalidate the queue, invoke the tested stop response and latch the fault. A previously computed backup is usable only while its assumptions still hold. Test what happens if this whole process freezes. A hardware fault needs protection independent of this software. Require inspection, explicit reset and fresh observations before a new plan. Never auto-resume when an obstacle disappears.

## Test the trade-off

Only in simulation, run the same seeded scenes with raw proposals, a stopping check and a predictive filter. Inject an elbow-side obstacle, late depth, an occluded object, a frozen frame, a stuck solver and a policy returning after reset. Score true minimum clearance from simulator geometry, penetration count, task completion, unnecessary stops in clear scenes, correction size and time to rest. Replay can test rejection logic. Only a closed-loop trial can show the effect of a changed action on later observations.

During supervised hardware demonstrations first log hypothetical filter decisions without giving the learned policy motor access. Retain independent protection for every run. Publish a trace of one avoided collision in simulation alongside a clear-scene failure where intervention disrupted a good grasp. Other groups are already studying [VLA safety filters](https://arxiv.org/abs/2606.09749). The useful contribution here is a reproducible measurement of the trade-off on an accessible arm.

[Back to the plan](../README.md) · [Experiments and scores](experiments.md)
