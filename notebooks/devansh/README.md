# Rapid Adaptation Rover Lab Notebook

**Devansh Agarwal · ECE 445 · Team 39 · Fall 2026**  
Teammates: Bhavya Agrawal and Srish Vijay. TA: Aniket Chatterjee.

[Proposal and mechanical design](#proposal-and-mechanical-design) · [Design review and fabrication](#design-review-and-fabrication) · [Assembly and troubleshooting](#assembly-and-troubleshooting) · [Final verification](#final-verification) · [References](#references)

## Proposal and mechanical design

### 2026-08-30 — Initial idea
**Objective.** Identify a senior design project.  
**Record.** We proposed building a rapid-adaptation rover and pitched the idea. The proposal later defined the engineering problem as maintaining commanded forward speed and yaw when payload, incline, or drag changes the rover’s response to motor duty.

### 2026-09-06 — Pitch feedback
**Objective.** Review the TA’s comments.  
**Record.** We received comments and planned a Monday response.

### 2026-09-10 — Project approval
**Objective.** Resolve questions about the project scope.  
**Record.** The professor responded to our concerns and approved the project.

### 2026-09-15 — First TA meeting
**Objective.** Agree on how to start.  
**Record.** We met with the TA over Zoom and discussed initial approaches and how to proceed.

### 2026-09-18 — Proposal review and submission
**Objective.** Review the proposal, including the initial mechanical concept, before submission.  
**Record.** We reviewed the proposal for issues and submitted it. The initial side-view sketch shows the large driven wheel near the middle and small support wheels. The concept used differential drive so independent left and right commands could control forward motion and turning. The proposed evaluation included nominal driving, payload changes, an incline, and a measured opposing force.

### 2026-09-21 — Machine shop consultation
**Objective.** Review wheel placement and chassis packaging with Greg.  
**Record.** We discussed moving the large driven wheels rearward and putting small caster wheels at the front. The next drawing needed to show dimensions, PCB placement, and attachment points before fabrication.

### 2026-09-22 — Second TA check-in
**Objective.** Get advice on the mechanical plan and upcoming assignments.  
**Record.** We updated the TA on the machine shop discussion and asked about upcoming work.

### 2026-09-23 — Procurement planning
**Objective.** Identify parts to buy and evaluate sourcing options.  
**Record.** We discussed battery and other purchases, including whether ordering through the shop would be cost-effective.

### 2026-09-25 — Team contract
**Objective.** Finish our team contract.  
**Record.** We completed and submitted the contract.

## Design review and fabrication

### 2026-09-28 — PCB routing and ordering decision
**Objective.** Assess whether the PCB was ready for the week’s submission.  
**Record.** Bhavya finished most of the layout. We went through the connections that still needed routing and discussed whether we could make the first fabrication round.

### 2026-09-29 — Third TA meeting
**Objective.** Coordinate the design document and the next machine shop discussion.  
**Record.** We discussed document work and the upcoming shop meeting.

### 2026-09-30 — Control and interface documentation
**Objective.** Document how observations and requested duty reach the actuators.  
**Record.** The original architecture assigned learned inference to a Raspberry Pi and real-time acquisition, command handling, and PWM to the STM32. The STM32 would send telemetry and apply command and safety limits before driving the two DRV8874 bridges. The design used a 20 kHz PWM carrier and a 50 Hz policy update. The design-stage short-duration motor current target was about 1.2 A per motor.

**Equations (1) and (2).** With wheel radius `r`, track width `b`, and angular speeds `ωR` and `ωL`, forward speed is `v = r(ωR + ωL)/2` and yaw rate is `ωz = r(ωR − ωL)/b`. The first follows by averaging the two wheel tangential speeds. The second follows by dividing their difference by the track width. Slip can invalidate the speed estimate, so the test design used floor-referenced optical flow.

**Equation (3).** The 33 mΩ shunt and nominal INA240A1 gain of 20 V/V give `I = (Vout − Vzero)/(20 × 0.033 Ω)`. The chain has a nominal slope of 0.66 V/A. Measure the zero-current output before applying the conversion and check gain against a known current.

### 2026-10-02 — Mechanical design decision
**Objective.** Finalize the chassis approach with the machine shop and reconcile the remaining component choices.  
**Record.** We met with Greg and agreed on the design direction. We discussed components and planned to finish the design document around those decisions.

### 2026-10-03 — Review preparation
**Objective.** Prepare to explain the design document at review.  
**Record.** I reviewed my assigned section of the design document to prepare for the design review.

### 2026-10-04 — Chassis drawing handoff
**Objective.** Give the shop the finalized rover layout.  
**Record.** I sent Greg the detailed mechanical drawing. The design-review package shows the resulting multi-view layout.

### 2026-10-05 — Design review
**Objective.** Present the design and receive feedback.  
**Record.** We presented the design document. At this stage, requirements covered motion tracking, improvement over fixed latent, recovery after measured drag, and controller timing and stop behavior. The board separated battery/motor power, regulated logic, and an independent hardware enable. The proposed evaluation used calibrated encoder, current, voltage, load-cell, optical-flow, and IMU measurements.

**Figure 1.** Design-review [rover layout](figures/rover-layout.png), [power and safety diagram](figures/design-power-safety.png), and [disturbance test setup](figures/physical-drag-test-setup.png).

### 2026-10-07 — PCB submission
**Objective.** Finish the PCB revision and submit the fabrication files.  
**Record.** Bhavya updated the PCB and completed the audit. We sent the board to the TA for inspection and submitted it for the second order round.

### 2026-10-10 — Final parts list
**Objective.** Finalize the order list.  
**Record.** We reviewed the outstanding parts and consolidated the final list. The final report preserves the grouped Rev E fabrication inventory and the parts estimate of $512.69.

### 2026-10-13 — Breadboard connection failure
**Objective.** Bring up a development board and load-cell path for the breadboard demo.  
**Record.** We tried several lab development boards. Device Manager showed Bluetooth serial ports, but we could not get a usable ST-LINK connection. We stopped before we could finish the load-cell setup.

### 2026-10-14 — Breadboard demo
**Objective.** Show the breadboard work to the professor and TA.  
**Record.** We showed our breadboard setup. Yesterday's ST-LINK issue limited what we could finish before the demo.

### 2026-10-20 — Development-board replacement
**Objective.** Prepare a suitable board for the progress demo.  
**Record.** We received a board that matches the project specs. We plan to use it for the next demo. Serial enumeration and the load-cell retest are still open.

## Assembly and troubleshooting

### 2026-10-26 to 2026-11-03 — PCB assembly and first bench test
**Objective.** Check delivered parts, assemble the PCB and start bench verification.  
**Record.** We started PCB fabrication and integration around October 26. I led the physical assembly of the PCB and rover, with Srish also working on the PCB. We recorded a PCB test on November 3. Individual measurements from that session are unavailable.

**Figure 2.** Rover assembly and PCB photos. The views show the chassis, electronics enclosure, and wiring during integration. The capture dates are unspecified.

- [Overhead view](figures/rover-overhead.jpg) showing the installed PCB, external board, and wheel placement.
- [Enclosure and wiring](figures/rover-enclosure-wiring.jpg) showing the PCB headers, screw terminals, and harness routing.
- [Oblique chassis view](figures/rover-chassis-oblique.jpg) showing the enclosure mounts, front casters, and rear drive wheels.
- [Control PCB close-up](figures/control-pcb-close-up.jpg) showing the assembled board, silkscreen labels, and connectors.

### 2026-11-09 to 2026-11-16 — STM32, drive, and latch bring-up
**Objective.** Bring up the STM32 and check the motor and enable paths.  
**Record.** Srish and I installed and tested the STM32 and checked the motor and enable paths. The latch dropped in one test, and the STM32 rebooted in another. We did not have synchronized traces to tell whether they had the same cause.

For the next bench check, Figure 3 shows the J14 stop loop and J15 ARM input at U9, Q1 reverse protection, D2 transient suppression, and the U12/Q2 dump-resistor path at J5.

**Figure 3.** Rev E schematic sheets from the final report: [hierarchy](figures/rev-e-hierarchy.jpg), [power](figures/rev-e-power.jpg), [bus monitor](figures/rev-e-bus-monitor.jpg), [MCU](figures/rev-e-mcu.jpg), [left drive](figures/rev-e-left-drive.jpg), [right drive](figures/rev-e-right-drive.jpg), [encoder](figures/rev-e-encoder.jpg), [IMU](figures/rev-e-imu.jpg), [safety](figures/rev-e-safety.jpg), and [supervision](figures/rev-e-supervision.jpg).

### 2026-11-27 — External-sensor bench work
**Objective.** Check the instruments used to assess disturbance and recovery.  
**Record.** We worked on the sensor bench setup and scope troubleshooting. In a slow traverse, optical flow differed from the reference by 0.0336 m/s. Two timed gyro checks gave errors of 0.0472 and 0.0443 rad/s. The flow error was larger than the 0.02 m/s half-width of our recovery band, so we need to calibrate on the test surface before judging recovery. Our calibration target is 0.005 m/s.

### 2026-11-28 — Regulator fault and sensor checks
**Objective.** Identify why drive was disabling and check sensor readouts while power troubleshooting continued.  
**Record.** The driver kept disabling. We found repeated shorts around the 3.3 V regulator U2. The voltage returned to normal after we removed it. A borrowed replacement worked at first and then failed. We stopped swapping regulators and asked for more parts. We suspect a soldering issue but have not isolated the cause. We checked IMU output in PuTTY and saw the optical-flow readings change when we moved the rover.

**Proposed diagnostic retest.** With motor power disconnected and drive disarmed, inspect U2 and nearby joints under magnification and check resistance from the 3.3 V rail to ground before applying power. Use a current-limited supply and log input voltage, output voltage, and current for the unloaded logic rail, then add the MCU and sensor loads in stages. Record the rails and DRIVE_EN together before repeating a restrained motor test. The external logic supply used during integration bypassed the original onboard regulation path.

### Late November — Controller deployment revision
**Objective.** Run inference and motor control on the final hardware.  
**Record.** We moved the exported C policy onto the STM32G431, replacing the Pi-to-STM32 UART command path. The implemented motor drivers use a nominal 0.538 A regulation setting. At 50 Hz, the firmware stores 30 frames of 20 onboard values. The encoder outputs eight latent values. The actor combines those with the latest 20 values to request two signed motor duties. We apply duty limits and check the hardware enable before driving the motors. We use optical flow and load-cell force to evaluate the rover separately from the policy inputs.

**Equation (4).** The policy period is `1/50 Hz = 20 ms`, giving a 30-frame buffer duration of about `30/50 = 0.60 s` and an actor input dimension of `20 + 8 = 28`.

![Implemented architecture with the independent drive-enable latch](figures/final-architecture.png)

**Figure 4.** Final report system block diagram showing onboard inference, the drive-enable latch, and independent test sensing.

## Final verification

### 2026-11-30 — Final demo and physical drag trials
**Objective.** Evaluate adaptation benefit (HL2) and disturbance recovery (HL3) under approximately 1 N of backward drag.  
**Setup.** On a level lane, command 0.10 m/s forward and 0 rad/s yaw. Apply backward drag at about 1 s. Measure load-cell force independently, downward optical-flow speed, and IMU yaw rate. Use identical speed references and analysis windows for five matched adaptive and fixed-latent pairs. The fixed controller holds a nominal latent and shares the same actor weights. The design procedure specifies a force midpoint crossing sustained for 50 ms as onset. We plotted drag onset for each run. The load-cell filter delay and exact RMSE window still need to be documented.

**Calibration.** We calibrated optical flow with a timed 1 m traverse before the trials and reported forward-speed uncertainty ≤0.005 m/s. The calibration reference is `vref = distance / elapsed time` (Equation 5). A repeatable check would retain traverse times, floor surface, sensor height, and residuals across speeds, as well as load-cell tare and known-force checks and gyro bias readings before the run. We have the calibration summary. We still need the raw traverse readings to check the uncertainty independently.

**Equation (6).** For synchronized samples in the same analysis window, `RMSE = sqrt(sum((vmeasured − vrequested)^2) / N)`, where `N` is the number of samples.  
**Equation (7).** Relative improvement is `100 × (mean RMSEfixed − mean RMSEadaptive) / mean RMSEfixed`. The means give an absolute difference of 0.04788 m/s and a relative reduction of 91.44%.

**Table 1.** Paired forward-speed RMSE from the demo and final presentation.

| Pair | Fixed latent (m/s) | Adaptive (m/s) |
| --- | ---: | ---: |
| 1 | 0.05506 | 0.00461 |
| 2 | 0.04892 | 0.00454 |
| 3 | 0.05569 | 0.00445 |
| 4 | 0.05109 | 0.00414 |
| 5 | 0.05107 | 0.00468 |
| Mean | 0.05236 | 0.00448 |
| Sample standard deviation | 0.00289 | 0.00021 |

The measured reduction clears our 10% target. We still need to document the speed measurement resolution to close out the requirement.

**Figure 5.** Representative physical drag trials with [adaptive control](figures/drag-adaptive-example.png) and [fixed-latent control](figures/drag-fixed-latent-example.png). Table 1 gives results for all five pairs.

For recovery, use the measured load-cell onset and find a continuous ≥0.5 s interval within 1.5 s with speed in 0.08–0.12 m/s and yaw rate within ±0.10 rad/s. At least four of five trials must meet the criterion. All five runs met the recovery check on the plots. Run 1 lies exactly at the stated minimum-speed boundary to the shown precision. Calibration and force acquisition/filter timing affect confidence in the result.

**Table 2.** Reported adaptive recovery runs.

| Run | Drag onset (s) | Minimum speed (m/s) | Peak absolute yaw rate (rad/s) |
| --- | ---: | ---: | ---: |
| 1 | 1.16 | 0.08000 | 0.04930 |
| 2 | 0.99 | 0.08190 | 0.04490 |
| 3 | 0.87 | 0.08486 | 0.04610 |
| 4 | 0.96 | 0.08323 | 0.03681 |
| 5 | 0.99 | 0.08236 | 0.04244 |

### 2026-11-30 — Timing, shutdown, and subsystem results
**Objective.** Verify PWM, sensor measurements, policy timing, and independent drive disable.  
**Record.** We checked PWM, sensor readings, and telemetry. We also ran a recorded-input timing test with the motors disabled and checked DRIVE_EN on command loss with motor power disconnected. Table 3 summarizes the subsystem readings. We still need to verify ten minutes of operation with valid observations and both motors active.

**Figure 6.** [Command-loss oscilloscope capture](figures/command-loss-scope.jpg). DRIVE_EN went low 100 ms after the last accepted heartbeat.

**Table 3.** Subsystem verification summaries. C1, C5, S3, L1, and L2 values are reported in the demo tables.

| Check | Setup or reference | Reported result |
| --- | --- | --- |
| C1 PWM and service timing | Observe both PWM channels and record service cycles | 19.998–20.002 kHz on each channel. Service interval 0.999–1.000 ms. Zero overruns in 60,000 cycles. |
| C5 concurrent telemetry | Check sequence, monotonic timestamps, direction and duty reporting | 60,000 packets in ten minutes. Zero reported gaps, duplicates, timestamp reversals, or direction/duty mismatches. |
| S3-1 encoders | Compare both wheels in both directions against timed distance across 0.05–0.30 m/s | Maximum absolute error 0.0045 m/s. At 0.30 m/s reverse, left 0.2955 and right 0.3041 m/s. |
| S3-2 current | Compare amplifier/ADC readings to reference over −1.50 to +1.50 A | Maximum absolute error 0.024 A in the table and 0.031 A at 50% PWM duty. At +1.50 A, left 1.524 and right 1.481 A. |
| S3-3 battery sense | Compare ADC-derived voltage to multimeter at 10–13 V, unloaded and loaded | Maximum absolute error 0.06 V. At 13.00 V, unloaded reading 13.05 V and loaded reading 12.94 V. |
| L1 temporal model | Exercise nominal, 5° incline, and ~1 N drag conditions | 30 frames and eight latent values. Mean latent norms 1.37, 1.74, 1.58. The demo reports matching hashes. Underlying before-and-after logs are unavailable. |
| L2 powered inference | Both motors running, valid observations and 100 Hz telemetry, 3,300 cycles | 2.07 ms maximum inference and 8.76 ms maximum full loop against 10 and 20 ms targets, with zero reported misses. Underlying timing logs are unavailable. |

Recorded demos show motor operation, hardware stop, encoder output, and IMU and optical-flow response. The original deck contains the recordings. C2’s Pi command link was superseded by onboard inference. Command freshness, the independent stop, and deliberate manual re-arm still apply. For a complete powered retest, document the external command source and firmware hash, check both powered driver outputs and DRIVE_EN on stale and invalid commands, then log ten minutes with valid observations and both motors active. Use a restrained setup and verify the normally closed stop and re-arm behavior under controlled conditions.

### 2026-12-01 — Recorded simulation comparison (HL1)
**Objective.** Compare adaptive, fixed latent, and PI controllers over the same simulated scenarios.  
**Record.** We ran the C controller in Isaac Gym with five trials per controller per condition. We used PI gains of `Kp = 0.2` and `Ki = 0.01`. Adaptive control met both tracking limits in all 35 simulated trials (speed RMSE at most 0.02 m/s and yaw RMSE at most 0.10 rad/s). It improved most over fixed latent on the incline and in the combined scenario. Fixed latent had slightly lower speed error in the nominal and 25% payload runs.

**Table 4.** Mean simulated forward-speed RMSE (m/s).

| Condition | Adaptive | Fixed latent | PI |
| --- | ---: | ---: | ---: |
| Nominal | 0.00465 | 0.00433 | 0.06533 |
| 25% payload | 0.00476 | 0.00420 | 0.05634 |
| 50% payload | 0.00466 | 0.00477 | 0.03415 |
| Incline | 0.01074 | 0.01993 | 0.06422 |
| Drag | 0.00620 | 0.00734 | 0.06308 |
| Turning | 0.00743 | 0.00760 | 0.05992 |
| Combined | 0.00814 | 0.02730 | 0.05290 |

### 2026-12-02 — Point 4 timing and hardware-stop evidence

**Objective.** Cross-check STM32 timing against the oscilloscope and document the command-loss and hardware emergency-stop tests.

**Diagnostic timing.** The recorded-input run with motors disabled lasted 626.73 s, exceeding the 600 s target by 26.73 s. The log measured 49.999202 Hz for policy updates and recorded 62,674 telemetry records at 100 Hz, with zero missed deadlines and zero sequence breaks. On the oscilloscope, successive timing pulses were 20.000 ms apart. The timed-work pulse was 1.800 ms wide, within 0.005 ms of the 1.795 ms maximum reported by the log.

**Command-loss test.** With the 12 V motor supply disconnected, DRIVE_EN went low 100 ms after the last accepted heartbeat. This measured the logic-enable response with 1 ms of margin against the 101 ms limit.

**Hardware emergency-stop test.** In the separate powered bench video, opening the normally closed stop loop by disconnecting the shorting wires at J14 stopped both motors. The clip documents the stop qualitatively. The 100 ms measurement comes from the separate command-loss scope capture. We ran the ten-minute diagnostic with the motors disabled.

**Figure 7.** [Oscilloscope capture of the 1.800 ms timed-work pulse](figures/point4-timed-work-scope.png) and [powered J14 emergency-stop video](figures/point4-j14-emergency-stop.mp4).

### 2026-12-07 — Final presentation and report
**Objective.** Summarize the implemented design, evidence, and outstanding verification.  
**Record.** I presented the PCB architecture, including the sensor inputs, motor drivers, and stop circuit. I also helped troubleshoot the PCB and put together the verification results for the report. The final demo PCB was nonfunctional, and we still had not isolated the cause. We used earlier bench results to show which functions we had tested.

## References

1. D. Agarwal, S. Vijay, and B. Agrawal, *Rapid Adaptation Rover: Learned Dynamics Compensation for a Differential Drive Robot*, ECE 445 design document, University of Illinois Urbana-Champaign, Fall 2026. Rover layout, power and safety diagram, and disturbance test setup (Figure 1). [Design document PDF](references/rapid-adaptation-rover-design-document.pdf)
2. D. Agarwal, B. Agrawal, and S. Vijay, *Rapid Adaptation Rover: Learned Dynamics Compensation for a Differential-Drive Robot*, ECE 445 final report, University of Illinois Urbana-Champaign, December 2026. Rev E schematic sheets (Figure 3), implemented system block diagram (Figure 4), and command-loss oscilloscope capture (Figure 6). [Final report PDF](references/rapid-adaptation-rover-final-report.pdf)
3. Team 39, *Rapid Adaptation Rover Final Demo*, ECE 445 verification slides and recordings, Fall 2026. Representative physical drag trials with adaptive and fixed-latent control (Figure 5).
4. Team 39, *Rapid Adaptation Rover Final Presentation*, ECE 445, University of Illinois Urbana-Champaign, Fall 2026.
5. D. Agarwal, S. Vijay, and B. Agrawal, *Rapid Adaptation Rover: Learned Dynamics Compensation for a Differential Drive Robot*, ECE 445 project proposal, University of Illinois Urbana-Champaign, September 17, 2026. [Proposal PDF](references/rapid-adaptation-rover-proposal.pdf)
6. Team 39, *Point 4 | Real-Time Control & Safety*, ECE 445 evidence report, December 2, 2026. Oscilloscope capture of the 1.800 ms timed-work pulse (Figure 7).
7. Team 39, *Powered J14 emergency-stop video*, December 2, 2026 (Figure 7).
8. Team 39, *Rover assembly and PCB photos* (Figure 2).
