# MECO 8324 Remy (2026)

Local MoSim Rebuilt robot mod using the supplied 8324 FBX and the supplied 2026-Rebuilt shooter calibration tables and drivetrain dimensions.

## Controls (revision 1.22.0)

Remy has its own driver bindings based on `2026-Rebuilt/RobotContainer.java`. Xbox names are shown; other gamepads use the corresponding face-button positions. Existing global Rebuilt binding overrides do not replace these Remy defaults.

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Camera-relative drive (MoSim standard) | WASD | Left stick |
| Turn | J / L | Right stick horizontal |
| Flip camera | Space | Right-stick click |
| Restart match | R | Start / Menu (three lines) |
| Deploy and run intake | Hold Shift | Hold RT |
| Eject | Hold I | Hold LT |
| Deploy intake only | Semicolon | D-pad up |
| Stow intake (manual priority) | Z | D-pad down |
| Auto-aim at hub in your zone or ferry outside it | Hold K | Hold A / south |
| Feed shooter | Hold E | Hold RB |
| Select hub preset (30 RPS, hood 0°) | Q | X / west |
| Select ferry preset (55 RPS, hood 17.64°) | V | Y / north |
| Stop shooter | O | B / east |
| Pause | Escape | Select / View |

For an aimed shot, hold **A + RB** (keyboard **K + E**). For a preset shot, press **X** or **Y**, then hold **RB**. Aiming and feeding are separate, as in the real driver code. Releasing A stops the calculated shot. While RB is held, the intake runs continuously. Feeding waits for initial readiness, then stays active until release, shooter stop, or a change of automatic target. The rack retracts toward 0.13 m extension at a commanded 0.10 m/s; releasing RB deploys it again unless manual stow is active. These are the supplied Java ShotIntakeSettings defaults, not live dashboard preferences. Aimed feeding initially waits for heading and hood alignment; preset feeding does not auto-aim. Driving uses MoSim’s normal camera orientation, camera flip, and sensitivity settings.

This maps the primary driver controller. The separate copilot-only bindings from the Java project and climbing are not implemented.

## Revision 1.22.0

- Hub auto-aim uses the real hood table and calculates roller speed from the release position, hood angle, gravity and hub height. Manual presets and ferry targeting are unchanged.
- The drivetrain compensates for some of the turning force from fuel shifting in the hopper. The correction is limited to four-wheel contact and switches off while feeding.
- During automatic feed, the rack uses the existing manual retraction force limit if it falls more than 3 cm behind its target. The commanded stroke and D-pad override are unchanged.

## Revision 1.21.0

- Tuned against 2910 ReBlitz, introduced in MoSim 26.5. The released 26.5.4 controller and this project's player build have matching input, swerve and wheel-force calculations.
- Uses MoSim's native stick response, 4.2 m/s maximum drive speed, ReBlitz's tire grip and a nominal 606.8°/s rotation scale. The strongest turn requests taper progressively above 75% of the full input range to account for Remy's shorter wheel spacing. Adjusted chassis yaw inertia to match stopping and reversal behavior with Remy's wheel spacing.
- While lined up, the left stick allows small corrections at 12% speed for hub shots and 40% for ferry shots. Manual turning uses 30% speed during those shots. Full movement returns when aiming and feeding are released.

## Revision 1.20.0

- Manual steering and camera-relative driving use MoSim's native stick processing, matching FiT 6800 V2. The turn speed slider scales a maximum derived from wheel spacing and the 4.6 m/s drive limit.
- Matched 6800 V2 motor gains, acceleration and supply current limits, gearing, mechanical losses and tire grip. Remy retains its own mass and wheel positions.
- Holding A or feeding an active preset stops translation to line up a shot. Release aim and feed to drive again. The shooter can pass under the trench with drive enabled.

## Revision 1.19.0

- Hold A (K) to aim at the hub inside your alliance zone. Outside it, Remy selects the nearest alliance pass target, adjusts for chassis motion and calculates wheel speed for the distance using the ferry hood angle.
- Hold RB (E) to feed. When crossing the zone boundary or switching pass targets, feeding waits for alignment again. X and Y still select manual presets.

## Revision 1.18.0

- Restored the 1.16 steering implementation and configuration, reverting the 1.17 steering changes: 720 degrees/s maximum, the previous 6% deadband/response curve, and 0.1 V motor static feedforward. Existing sensitivity preferences remain intact.
- D-pad down (keyboard Z) now takes priority over intake/deploy and automatic feeding. It commands full retraction immediately, bypassing the slow 0.10 m/s feed-target ramp, including during shooter spin-up and active feeding.
- A tap latches manual stow. Releasing D-pad down or RB does not redeploy the intake. D-pad up or a fresh RT/LT press clears the override and returns to normal intake/feed control; an already-held trigger cannot cancel it. Stow wins if conflicting buttons are pressed together.
- The partial-stroke fuel guide yields during manual stow so it cannot bridge the conveyor at full retraction. Manual stow also increases the rack actuator damping/force limit to 3000/1500 while preserving the normal automatic stroke settings and velocity limit. Shooting and intake roller operation continue through the normal controls.
- Automated controller priority tests passed held-trigger, spin-up, active-feed, tap/release and redeployment cases. In a packed shooting test, the rack fully retracted with RB still held and all 67 tracked fuel launched with none remaining jammed. A packed high-angle shot also reached full retraction with no remaining jam; 57 of 61 tracked fuel were detected launching (four launches were not confirmed).

## Revision 1.17.0 (steering reverted in 1.18.0)

- Matched manual controller steering to the supplied Java `RobotContainer` and `DrivetrainConstants`: linear right-stick input, a 5% neutral deadband, and a 7 rad/s (401.07 degrees/s) maximum request. Removed the earlier boosted response curve and 720 degrees/s limit.
- Send one direct rotational request through MoSim's `TurnAssist` override instead of cancelling and adding to the processed input. Camera-relative translation, keyboard turning and automatic aiming retain their normal paths.
- Removed the simulator drive motor's 0.1 V static feedforward, following the 1678 and 2910 MoSim configurations. The copied hardware compensation added roughly 7–8 degrees/s to small turn commands in this simulator; zero static feedforward brings empty, steady-state turn rates within about 0.6% of the requested rate. Other motor gains, gearing, current limits and wheel geometry are unchanged.
- At 100% turn sensitivity, controller tests measured 23.94 degrees/s at 6% stick, 39.91 at 10%, 199.53 at 50%, and 399.03 at full stick. Full-turn release settled below 1 degree/s in about 0.39 seconds, compared with 0.62 seconds before this revision. Tests include reversals, combined translation/turning and +/-4% neutral noise.
- Set MoSim's **turn speed to 100%** for the real code's full configured turn rate. Lower slider settings still scale it proportionally; existing user preferences are not overwritten. This matches the supplied code's commands, not a measured physical-robot dynamics model.

## Revision 1.16.0

- Replaced the animated expanding panels and procedural cord skin with MoSim's native `NetSolver` and net material, using the supplied Citrus Circuits 1678 prefab as the reference. Fuel now deforms the net through soft-body collision and spring constraints; there is no fuel-count-driven roof lift.
- The net attaches to the fixed frame at the rear and follows the sliding intake at the front. A 10-by-10 simulation grid, slack, compliance and collision radius are tuned for Remy's hopper. Fuel contacts at the existing walls and guides remain in place.
- The loaded virtual-gamepad test collected 64 fuel, retained all 64 through driving, turning and reversing, then launched and scored all 64 with no fuel remaining. Capacity remains a physical packing result, targeting 60–70 with the intake deployed.
- The earlier 0.14 m animated lift limit no longer describes the net: its shape comes from the native solver. 4414's Rebuilt prefab is not included in this source checkout; 1678's actual solver/material setup was inspected directly.

## Revision 1.15.0

- Replaced the rigid-looking net grids during gameplay with segmented cords. The empty cover drapes slightly; a full hopper rounds the cover into a curved crown and bows the side netting outward while keeping its lower edges attached.
- A damped response to chassis acceleration adds small, settling flex. This is a procedural visual net, not a full cloth simulation. Its meshes are owned by each robot instance and released when the robot is destroyed.
- The 1.14 fuel contacts, expansion limit, intake, and shooting controls remain in place to preserve the tested 60–70-fuel capacity. Visual cords stretch independently of the collision surfaces.

## Revision 1.14.0

- The retaining net expands upward as fuel fills the deployed hopper, with a maximum rise of 0.14 m. Matching side netting and fuel contacts extend with the cover so the extra space stays enclosed. The frame and intake stroke retain their original dimensions.
- The cover stays expanded while feeding and fuel remains underneath, then returns gently as the hopper empties. Expansion is capped; it does not keep growing with additional fuel.
- Capacity targets 60–70 fuel with the intake deployed. Automated virtual-gamepad tests collected 67 fuel, retained all 67 through driving, turning and a reverse burst, and launched all 67 with no tracked fuel remaining. Capacity depends on packing and intake position; overflow is not extra storage.

## Revision 1.13.0

- Reduced reverse-acceleration nose dive by lowering the simulated chassis center of mass from 0.16 to 0.08 m, without shifting it forward/rearward or changing mass, wheel geometry, ground clearance, or steering settings.
- Added bounded pitch spring/damping support only when all four wheels contact nearly horizontal ground at matching heights (within 15 mm). It disengages on slopes, uneven contact, or loss of wheel contact; chassis rotation is not locked.
- Controller tests cover full-stick reverse, release/braking, forward acceleration, and repeated reverse with the intake stowed/deployed and 24 fuel onboard. The loaded test retained all 24 fuel and kept positive support at every wheel; peak pitch was about 0.62 degrees. Bump passage still allows the robot to follow the terrain normally.

## Revision 1.12.0

- Made manual controller steering more responsive near center with a 6% neutral zone and a continuous response curve. Reads only gamepad axes assigned to this robot's Rotate action and retains the MoSim turn-speed slider. Keyboard turning, camera-relative translation, and automatic aiming keep their normal paths.
- Maximum turn speed remains 720 degrees/second at 100%. Controller tests cover small stick positions, progressive increases, left/right reversals, release, combined driving/turning, and +/-4% neutral noise.
- Combined 225 fixed CAD renderers into 21 groups, reducing visible renderers from 666 to 462. All 106 material/body triangle counts and all 71 colliders are preserved. Transparent panels, moving rollers, and alliance bumpers retain their separate renderers.
- Enabled consistent physics interpolation for the chassis, rack, and hood to smooth rendered motion between physics updates. Editor frame-time measurements vary, so this does not guarantee removal of every system-level hitch.
- Virtual-gamepad regression testing retained full turn speed and zero sustained neutral drift. Standard aimed shooting scored 8/8 preloads. Physical Xbox-controller feel still needs testing in the installed game.

## Revision 1.11.0

- Sloped the hidden front fuel-contact plate away from the upper-roller pinch. A fuel-only feed guide engages near the retracted feeding position to clear the remaining perched fuel without blocking a full rack during retraction.
- Matched the supplied `agitateAndFeed`, `VolleyFeedGate`, and `ShotIntakeSettings` behavior: steady intake during RB hold, initial readiness followed by continuous feed, 0.10 m/s rack target motion to 0.13 m extension, and redeployment on release. Removed the earlier timed upper-roller reversal. Roller speeds remain MoSim approximations of the voltage-driven real mechanism.
- Packed aimed test: 50 fuel tracked at feed start, all 50 observed launching, zero remaining jammed; 48 of those scored. Packed high-angle test: 49 tracked, 40 launches observed, zero remaining jammed. The intake-mouth count and sampled launch detector do not establish perfect overflow retention. Standard preloads scored 8/8.
- Four fuel placed at the front plate dropped below the perched region during continuous intake. Empty flat-ground driving, reversal, and turning recorded 68 wheel-contact samples with all four wheels grounded and positively loaded; maximum sampled pitch was 0.274 degrees and roll 0.101 degrees. Wheel geometry was left unchanged because this test did not reproduce a single-point balance fault.

## Revision 1.10.0

- Added a thin inward-sloping, fuel-only contact on the hopper side of the intake crash bar. It prevents the nearby roller/wall contact from supporting fuel at bar height and directs it back into the hopper.
- This contact yields during feeding and reverse so the retracting rack cannot pinch rigid simulated fuel against the conveyor.
- The bar's CAD appearance and field/robot collision envelope are unchanged.
- Standard shooting scored 8/8 preloads. Packed aimed and high-hood tests completed with no fuel remaining jammed.
- A four-fuel placement test compared idle and held-RT behavior. The previous setup produced stationary samples at the bar; the revised contact produced none during the powered test interval.

## Revision 1.9.0

- Strengthened the hood position drive against packed-fuel pressure. Previously, a full load held the hood about 3° away from its requested angle and prevented the existing aim-ready check from enabling feed. The alignment check remains in place.
- Increased the main shooter wheel’s compliant contact depth to preserve a usable path for MoSim’s rigid fuel at high hood angles.
- Shortened the upper guide’s rear edge to leave room for fuel exiting at the maximum hood angle.
- Added a second invisible, fuel-only guide over the front indexer roller. It directs fuel into the feeder entrance instead of letting the last row sit on top of the roller beneath the camera.
- Feeding now releases the holding floor immediately, allowing the remaining fuel to reach the rollers while the existing clearing pulse frees the rack.
- Moved the eight preloads clear of the new guide; checked that they do not overlap it at spawn.
- Full-hopper validation now collects 48 floor balls with eight preloads onboard before shooting, rather than treating the earlier 24-ball test as full capacity. The final aimed run launched and scored all 52 balls counted at feed start, with none remaining jammed. The 17.64° ferry run also left no fuel jammed; 51 launches were observed from its 52-ball starting load. Scoring is tracked separately from clearing a jam.

## Revision 1.8.0

- Added an invisible, sloped fuel guide across the pocket between the Limelight mount and flywheel. It directs loose fuel into the shooter channel rather than letting it perch above the flywheel.
- The guide only collides with fuel. It adds no visible printed parts and does not change contacts with the field or other robots.
- In a six-fuel drop test, three pieces remained perched with the previous geometry; all six cleared the pocket with the guide. Close-range shooting scored 8/8 preloads, and loaded feeding scored 24/24 fuel.

## Revision 1.7.0

- Increased the upper intake's effective contact clearance for MoSim's rigid fuel. This prevents the powered roller from pinning approaching fuel against the carpet; the CAD roller visuals retain their original position.
- Held-RT pickup collected 16/16 fuel in each tested slow, medium, and full-stick pass (approximately 0.77, 2.28, and 5.00 m/s peak speeds). The previous contact geometry collected 8/16 at medium speed and 9/16 at full speed. A deployed, unpowered medium-speed comparison collected 0/16.
- During sustained feeding, the upper roller briefly reverses to release fuel perched on top, then resumes normal transfer.
- Loaded turning retained all 24 added fuel within the hopper, with deployed rack drift below 0.3 mm. A loaded feed test scored all 24 fuel after the clearing-pulse change.
- Keep RT held while driving into fuel; releasing and pressing the trigger again is not required.

## Revision 1.6.0

- Corrected starting-position line detection: the selection model now has a collider tagged `Bumpers`, as required by MoSim's starting-line trigger.
- Restored standard Menu/Start restart binding; right-stick click remains camera flip.
- Raised manual turn range from 401 to 720 degrees/second at 100% turn speed. The MoSim slider scales this range; automatic shot alignment keeps its existing limits.
- Increased wheel suspension travel from 20 to 60 mm with the same resting ride height. Rounded, low-friction bumper contacts with the field reduce snagging; original contacts with fuel and other robots remain.
- Crest recovery testing kept wheel support after settling and drove off without the prior hesitation. Full-stick turn testing reached approximately 720 degrees/second.

## Revision 1.5.0

- Continuous RT intake releases the compliant holding floor so approaching fuel reaches the rollers without releasing/repressing the trigger. The guide closes when intake stops and still releases for reverse or retracted feeding.
- Added physical rack travel limits for the intended 0.30 m stroke. A loaded turning test with 24 extra fuel retained those pieces and kept the deployed rack within a fraction of a millimeter of its endpoint.
- Continuous intake collected 16 of 16 approaching fuel in the test course, compared with 4 of 16 in revision 1.4.0. The regression shooting test fed and scored all eight preloads.
- Starting-position selection now uses a dynamic body and a ground-contact collider, matching MoSim's movement/placement workflow.

## Revision 1.4.0

- Added overlapping fuel-contact walls along the extending hopper, and a sloped sliding floor. Original CAD panel collisions with the field remain intact.
- Added an intake holding surface while the rollers are stopped. It releases for intake, feed, or eject; the compliant floor guide releases during deliberate reverse ejection and when retracted onto the conveyor for feeding.
- Extended the fuel-only lower-chassis guard below carpet level to deflect hard simulated balls sideways before they wedge underneath. It does not collide with the field or alter wheel height.
- A 24-ball extended-hopper turn/reversal test retained all 24. A two-layer, 50-ball floor pile test kept four-wheel contact while crossing the pile. Pickup, normal eight-ball aimed shooting, and two-way trench passage were checked again.

## Revision 1.3.0

- Removed the spawn-heading drive override. Movement and right-stick turning use MoSim's normal controller path; robot-code shooter/intake buttons remain unchanged.
- Added a smooth, fuel-only lower-chassis collision volume to keep loose fuel out of the belly-pan and wheel gaps. It does not increase field-obstacle size or trench height.
- Corrected clear-panel blending and opacity, reduced pale diffuse metal, and increased contrast between brushed metal and dark parts. Field lighting is unchanged.
- Checked a 25-ball pile from multiple directions, low-speed reverse travel, camera-relative input while turning, intake, eight-ball aimed scoring, and trench clearance.

## Revision 1.2.0

- Replaced the side/rear net with a top retaining net and a sliding front section that follows the hopper. Fuel collides with the cover; the flexible net does not block the field.
- Moved preloads clear of feed rollers, stabilized roller contact damping, and corrected indexer/shooter core clearance.
- Added a stopped-indexer holding surface, reduced transfer speeds, and retract the rack during feeding.
- Strengthened the hood servo. After physical roller release, apply the supplied robot simulator's wheel-speed/efficiency calibration and 16° launch-zero offset once; actual hood angle and chassis velocity still affect the shot. Fuel is not teleported or steered toward the hub.
- Aimed feeding waits for heading within 2° and hood within 1° for 0.15 seconds.

## Retained from revision 1.1.0

- Corrected the radians-to-degrees turn limit: 7 rad/s, approximately 401°/s.
- Removed the inherited drivetrain height offset; all four wheel colliders now support the chassis. Added 20 mm suspension travel and reduced robot contact margins.
- Replaced the hood backer convex hull with contact segments following its CAD bend; enabled continuous speculative collision on the robot bodies.
- Restored CAD RGB values and retained the clear panels' transparency. Net strands share one mesh.

The prefab uses physical rack and hood joints, InteractionRollers, alliance-colored bumpers, and eight fuel preloads. Rack travel is 0.30 m; drive speed is 5.24 m/s with a 5.890909 gear ratio and four-inch wheels. Shooter speed and hood angle interpolate the supplied Java calibration table. This remains a simulation approximation of the real shooter; scoring depends on distance and motion.

Earlier revision validation used a virtual gamepad through Unity's Input System: eight of eight tracked fuel pieces scored at each of three positions, simultaneous aim/feed waited for alignment and scored eight, eight stayed contained during a two-way trench pass, and four floor fuel pieces were collected with eight preloads already onboard. Physical controller hardware still needs your test in the installed game.

## Build and install locally

Select `MECO 8324 Remy.asset`, then use Tools > Modding > Build Selected Modpack (Assets + Code). Use macOS as the active build target for this machine. Output is in `BuiltMods/rebuilt_meco_8324_remy/standaloneosx`.

Check that `modpack.json` has id `rebuilt_meco_8324_remy_assets` and modDll `MECO8324Remy.dll`, and that the DLL exists next to the bundle. If the asset build reloads metadata and produces blank manifest entries, run the code-only modpack build once after the asset build.

Copy the enclosing `rebuilt_meco_8324_remy` directory into the installed game's persistent-data `Mods` directory. This installation of MoSim uses `~/Library/Application Support/CascadeStudios/MoSim/Mods`. Restart MoSim to rescan local mods. This mod has not been published to Steam Workshop.
