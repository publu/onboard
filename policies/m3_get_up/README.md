# M3 get-up policy (`getup-script-v2`)

A get-up policy for the M3.2: from lying on the floor (on its back, front or either side) to the all-fours entry
pose of the gorilla policy, where the M3 runtime takes over (gorilla, then walk/rise as usual).

- `model.onnx`: input `obs` [1, 78], output `actions` [1, 23]; same `m3-walk-78x23-v1` contract as the released
  walk policies. Observation: `base_ang_vel (3), projected_gravity (3), joint_pos - default (23), joint_vel (23),
  previous actions (23), command (3, zeros)`. Joint target = `action_offset + action_scale * action`; both, and
  `default_joint_pos`, are in the ONNX custom metadata.
- `manifest.json`: joint order, units and sha256 (`5e74b7a5...`).

## How it is run

50 Hz, servo gains P16/D20 while getting up. Each attempt runs up to 7 s; the hand-off happens once the robot holds
the gorilla entry window for 15 ticks (gravity within 0.45 rad of the all-fours attitude, every joint within 0.8 rad
of the entry pose, body rate under 0.8 rad/s). The pose is then blended to the gorilla policy's nominal pose over 1.5 s
and handed to the runtime's gorilla mode (Kp 4 / Kd 0).

## Results

- Simulation (release MJCF with the identified HD1910 actuator, real-actuator mode): reached all fours in 12 of 12
  falls (front, back, left, right; 3 seeds each), 9 of them on the first 7 s attempt.
- Real M3.2: gets up from its back into gorilla in about 26 s end to end (bring-up, get-up, hand-off), repeatedly,
  including once automatically after being pushed over. Face-down on hardware is not yet confirmed.

The released policies in this repository are not modified. Licence: as the M3 policies (see LICENSE).
