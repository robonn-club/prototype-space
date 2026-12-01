---
title: Common mistakes
lede: >-
  The mistakes and wrong beliefs that cost robot builds, and young robotics companies, the most
  time, each with what to do instead. Drawn from studies of real bugs, surveys of developers and
  the guides of competition teams.
---

The ten below come up most often in those sources, or cost the most when they do; the areas
after them hold the rest. Lines in quotes are beliefs, the rest are habits. Studies and rules
checked 2026-11; [where these come from](#sources) is at the end.

## The ten that matter most {#first}

1. **Chasing features instead of reliability.** The rule student competition teams stress most.
   [Scope](#scope)
2. **Treating robot bugs as robotics problems.** In a study of 221 ROS bugs, over half were
   ordinary programming mistakes. [Software](#software)
3. **Names and connections that do not match.** The most common cause in a study of 121 bugs
   between ROS components. [Software](#software)
4. **Mixing up frames and units.** About one robotics question in ten on Stack Overflow is about
   coordinates. [Software](#software)
5. **Trusting the simulation.** Half of the developers who gave up on simulation said it was not
   realistic enough. [Simulation](#simulation)
6. **Screws and connectors that work loose.** Wiring is a common reason competition robots cut
   out. [Mechanics](#mechanics)
7. **Vibration and current next to the sensors.** Two of the crash causes ArduPilot reads from
   flight logs. [Sensing](#sensing)
8. **Running the robot from memory.** At the DARPA Robotics Challenge, operator errors were the
   biggest threat to the robots. [Safety](#safety)
9. **Believing a model's score.** Leakage between training and test data has undermined 648
   published papers. [AI](#ai)
10. **Founding in the wrong order.** Showing before filing a patent, or registering the company
    before applying for a stipend, closes those doors for good. [Founding](#founding)

## Scope {#scope}

Bites in [step 1, Plan](steps/plan.md), and shows up weeks later.

- **Chasing features instead of reliability.** A robot that does one thing every time beats one
  that does three things sometimes; "prioritize consistency" is the rule
  [[Game Manual 0 — rookie mistakes|the rookie-mistake guide of FIRST Tech Challenge teams]]
  stresses most. Make the one demo work five times in a row before you add anything.
- **Building every part separately and joining them at the end.** Weeks of separate work meet in
  the week before the deadline, and nothing fits. Get a rough version of the whole demo working
  end to end first, even driven by hand, then improve the whole. Makers call this spiral
  development.
- **Redesigning halfway through.** A better idea arrives every week, and each restart throws
  away the weeks already spent. Competition guides tell new teams to keep the chosen design
  unless it has a major flaw. Write the better idea down for version two.
- **"Using a kit is cheating."** Nobody judges a first build by its chassis. What is new is the
  job it does, so start from a base that already works and spend your weeks on that job.

## Simulation {#simulation}

Bites in [step 2, Simulate](steps/simulate.md), and again when the real robot arrives.

- **"It works in simulation, so it will work."** Simulators are kind: no delays, perfect sensors,
  friction that behaves, motors that never run out of torque. In a
  [[Challenges of robotics simulators|survey of 82 robotics developers]], a third had given up on
  simulation for a project, and half of those said it was not realistic enough. Add sensor noise
  and delay, set motor limits from the datasheet, and treat the simulation as proof of the logic,
  not of the performance.
- **Following a tutorial for the old Gazebo.** Gazebo Classic reached its end of life in January
  2025, but many tutorials and forum answers still use it, and its commands, plugins and launch
  files differ from today's [[Gazebo]]. Check that a tutorial names your ROS 2 release before you
  follow it.
- **Guessing masses and inertias.** A robot description with default values tips over, jitters or
  glides in simulation, and you end up tuning against the wrong physics. Take masses and inertias
  from the CAD model; the [[URDF tutorials]] show where they go.

## Mechanics and parts {#mechanics}

Bites in [step 3, Parts](steps/parts.md) and [step 4, Build](steps/build.md).

- **Screws and connectors that work loose.** Every run shakes the robot, and screws and plugs
  back off a little each time. Wiring is a common reason robots cut out in
  [[Game Manual 0 — rookie mistakes|student competitions]], and teams there
  [[WPILib wiring best practices|recheck screws every one to three matches]]. Pull on every
  connection after the first runs, recheck screws every few sessions, and use threadlocker on
  metal threads.
- **Adding joints you do not need.** Every extra axis is another motor, another cable and another
  thing to fail. Competition guides favour simple designs for this reason: use the fewest
  moving parts the demo allows.
- **Reading a servo's torque as usable torque.** The number on the box is usually stall torque:
  the load at which the servo stops and heats up. Plan on using about a third of it, and check
  the joint torques from your simulation against that.
- **Printing so the load pulls the layers apart.** A printed part is weakest between its layers,
  and twisting and compression are the forces new teams forget. Turn the part on the print bed
  so the force runs along the layers, not across them.
- **Printing outdoor parts in PLA.** PLA softens at around 60 °C, which a dark part in summer sun
  can reach. Print parts that live outdoors in PETG or ASA.
- **Buying a sensor with no ROS 2 driver.** A cheap lidar or camera without a maintained driver
  turns into a driver-writing project. Check that a driver supports your ROS 2 release before
  you order.

## Power and wiring {#power}

Bites in [step 4, Build](steps/build.md), often disguised as a software fault.

- **Running motors from the computer's 5 V pin.** A motor starting up pulls the voltage down and
  resets the board, which looks like a software crash. On a drone, a flight log that stops in
  mid-air is the sign [[ArduPilot — diagnosing problems with logs|ArduPilot's guide]] points to.
  Give the motors their own supply, sized for their stall current.
- **No common ground.** Two supplies without a shared ground leave signals with nothing to be
  measured against: motors twitch or ignore commands. Join the grounds of every board that talks
  to another.
- **Connecting 5 V signals to a 3.3 V board.** A [[Raspberry Pi]]'s pins run at 3.3 V and are not
  protected against 5 V, so an [[Arduino]] Uno's output can destroy one. Use a level shifter, or
  boards that run at the same voltage.
- **Sizing wires and fuses for the running current.** A stalled motor draws several times its
  running current, and thin wires heat up first. Size wires for the stall current, and fuse at
  the battery.
- **Running signal wires beside motor wires.** Motors put electrical noise on everything nearby,
  and a long sensor cable next to them resets sensors at random. Twist each pair of motor wires,
  keep signal wires short, and route the two apart.
- **Draining a LiPo flat.** Discharging below about 3 V per cell damages a pack, and a robot left
  switched on does it overnight. Set a low-voltage cut-off, and store packs at about 3.8 V per
  cell. The charging rules are in [step 4](steps/build.md).

## Software and ROS 2 {#software}

Bites from [step 2](steps/simulate.md) onwards. The best-studied area, and where the numbers are
clearest.

- **"Robot bugs are robotics problems."** In a [[ROBUST: 221 bugs in ROS|study of 221 bugs in
  seven ROS systems]], over half were ordinary programming mistakes and a third were build and
  dependency faults, more than the robotics-specific ones; only 15 of the 156 that failed at run
  time came with a test. Have a clean machine build the code after every change, let a type
  checker and a linter run, and add a test with every fix.
- **Names that do not match.** A node listening on `/scan` while the lidar publishes
  `/lidar/scan` raises no error; it just waits. Wrong names, namespaces and connections were the
  most common cause in a [[Interaction bugs in ROS|study of 121 bugs between ROS components]].
  List the connections the robot needs, and check each with `ros2 topic info -v` before you
  debug anything else.
- **Two nodes publishing the same transform.** The wheel controller and [[robot_localization]]
  both publish `odom → base_link`, and the robot jumps between their answers. Duplicate and
  missing transforms are a category of their own among
  [[Misconfigurations in ROS|ROS misconfigurations]]. Give every transform exactly one source;
  when you fuse sensors, switch the controller's transform off.
- **Mixing up frames and units.** A sensor mounted backwards in the robot description, or degrees
  passed where radians are expected, sends a robot the wrong way while every node reports
  success. Coordinates make up about one in ten
  [[Robotics questions on Stack Overflow|robotics questions on Stack Overflow]]. ROS works in
  metres, radians and seconds, with x forward, y left and z up; check every frame in
  [[Foxglove]]'s 3D view before you tune anything.
- **Following ROS 1 instructions.** ROS 1 reached its end of life in May 2025, yet much of what a
  search turns up, and much of what AI assistants suggest, is still ROS 1: `rospy`, `catkin`,
  `roslaunch`. Use [[ROS 2]] only, pick one release, and use the same one on every machine.
- **Expecting nodes to find each other on university Wi-Fi.** ROS 2 finds other computers with
  multicast traffic that shared networks often block, and in a room full of ROS users every robot
  hears every other. Test with `ros2 multicast receive` on one machine and
  `ros2 multicast send` on the other, bring your own router, and give each robot its own
  `ROS_DOMAIN_ID`.
- **Running fast control loops on Linux, or over Wi-Fi.** A [[Raspberry Pi]] running Linux does
  not keep exact time, and Wi-Fi now and then delays a message by hundreds of milliseconds. Close
  fast loops, such as motor speed, on a microcontroller, and send it goals rather than pulses.
- **Trusting device names.** `/dev/ttyUSB0` and `/dev/ttyUSB1` can swap at the next boot, and the
  motor driver receives the lidar's data. Open devices by their fixed names under
  `/dev/serial/by-id/`, or write a udev rule.

## Sensing and position {#sensing}

Bites in [step 4, Build](steps/build.md), and again in [step 5, Test](steps/test.md), where the
real room or field differs from the bench.

- **Mounting the flight controller or IMU where it shakes.** Vibration corrupts the position and
  height estimates. [[ArduPilot — diagnosing problems with logs|ArduPilot]] treats vibration below
  30 m/s² as normal and finds that above 60 m/s² nearly always causes trouble holding position or
  altitude. Soft-mount the board, balance the propellers or wheels, and read vibration from the
  log after every new build.
- **Putting the compass next to the power wires.** Current through nearby wires bends the compass
  heading, and a drone circles or flies off. ArduPilot accepts interference below 30% and calls
  jumps above 60% really bad. Mount the compass away from power cables, often on a mast with the
  GPS, and calibrate it against motor current.
- **"The IMU knows where the robot is."** An IMU measures turning and acceleration; integrating
  acceleration twice to get position drifts by metres in under a minute. Use it for orientation,
  and fuse it with wheel odometry in [[robot_localization]].
- **"GPS gives the position."** An ordinary receiver is good to a few metres, too coarse for a
  crop row. Centimetres need RTK, which needs a correction service and open sky; plan for both,
  or keep the first build indoors.
- **Measuring the sensor's position by eye.** A lidar turned two degrees off in the robot
  description smears every map and misplaces every obstacle, and calibration is a category of
  its own among ROS misconfigurations. Measure each mount, put it in the description, and check
  it against a straight wall.
- **Assuming a sensor sees everything.** A lidar misses glass, mirrors and matt black surfaces;
  depth cameras that measure with their own infrared light wash out in sunlight, and stereo depth
  loses blank walls. Test the sensor where the demo happens before you build around it.

## AI and learning {#ai}

Bites wherever a model replaces a piece of the robot. This area moves fastest.

- **"A foundation model will do the robot part."** In a 2025 [[LIBERO-Plus|robustness study]],
  vision-language-action models fell from 95% success to below 30% under modest changes of camera
  viewpoint or the robot's starting pose, and tended to ignore the instruction altogether. Models
  such as [[OpenVLA]] and [[openpi]] also need demonstrations from your robot and a strong GPU.
  For a first build, keep the robot classical and learn one piece: [[Ultralytics YOLO]] finds the
  object, [[MoveIt 2]] or [[Nav2]] does the moving.
- **Recording demonstrations carelessly.** A policy learns your habits: the same start pose, the
  camera in one place, the afternoon light. The [[LeRobot imitation learning guide]] suggests at
  least 50 episodes, 10 per object position, with the cameras fixed, and a test: you should be able
  to do the task yourself looking only at the camera images. Add variation slowly, once grasping
  works.
- **Believing a model's score.** Leakage between training and test data has undermined
  [[Leakage and the reproducibility crisis|648 published papers across 30 fields]]. Frames from one
  video in both sets make a detector look far better than it is. Split by recording session, and
  keep a test set from the real demo place.
- **Choosing the board before timing the model.** A model that runs smoothly on a laptop GPU may
  manage a few frames a second on a [[Raspberry Pi]]. Run it on the board in the robot in the
  first week; if it is too slow, a smaller model or an [[NVIDIA Jetson]] is the fix.
- **Training in a perfect simulator.** A walking policy trained with ideal motors and no delay
  falls over on the real floor. The
  [[Sim-to-real quadruped locomotion|2018 paper that brought a simulated gait to a real quadruped]]
  modelled the actuators and the latency first, then randomised the physics. Measure your motors
  and delay in [[Isaac Lab]] or [[MuJoCo]], and randomise what you cannot measure.
- **"The AI-written code is right because it runs."** In a [[RoboEval|benchmark of robot programs
  written by language models]], invented places and objects were the leading execution error for
  most models, and changing a single word of the request changed the results. Tell the assistant
  your ROS 2 release and your hardware, run its code in simulation first, and read every line
  that moves a motor. [More on AI that writes code](../docs/generative_ai_agents.md#ai-that-assists-development).

## Testing and safety {#safety}

Bites in [step 5, Test](steps/test.md), at the first motion after every change.

- **Running the robot from memory.** At the DARPA Robotics Challenge, operator errors were
  [[What happened at the DARPA Robotics Challenge|the biggest threat to the robots' performance]],
  often under time pressure. Write the start-up as a checklist and read it aloud before every
  power-on: stop within reach, battery checked, area clear, camera running.
- **"The stop button in the app is enough."** A software stop works only while the software does,
  and failing software is when you need the stop most. Fit a hardware switch that cuts motor power, within reach of
  whoever runs the test.
- **Standing within the arm's reach on the first run.** One flipped sign in one joint sends the
  arm the other way at full speed. Limit speed and torque for new code, and stand outside its
  reach.
- **Leaving propellers on at the bench.** A firmware test that spins the motors unexpectedly turns
  a drone into a blade. Every firmware and motor test happens without propellers, as the
  [drone track](tracks/drone.md#test) says.
- **Testing alone.** Nobody holds the stop while you watch the robot, and nobody films the run.
  Test in pairs.

## Showing it {#showing}

Bites in [step 6, Show](steps/show.md).

- **Never rehearsing the demo.** "The robot is only 50% of the equation," competition teams say of
  their drivers. Rehearse the whole demo, setup and start included, the way you will run it on
  the day.
- **Hiding how it was made to work.** Viewers have learned to ask whether a robot video was
  remote-controlled, sped up or the twentieth take. Say it on screen: autonomous or
  teleoperated, the playback speed, and how many runs worked.
- **Claiming more than the demo shows.** "An autonomous logistics platform" invites questions the
  build cannot answer; "drives between two desks, five times in a row" leaves nothing to argue
  with. Say exactly what it did, where, and how often.
- **"No licence means anyone can use it."** Without a licence nobody may legally reuse your code
  or designs, which defeats publishing them. Pick one with [[choosealicense.com]]; for hardware,
  the [[CERN Open Hardware Licence v2]].
- **"It's on GitHub, so it's free to sell."** Some code, models and datasets forbid commercial use
  or demand that you publish everything built on them. Read every licence you build on before the
  build becomes a product.

## Team and records {#team}

Bites at every step, and hardest when someone leaves.

- **Code on one laptop.** A stolen bag or a dead disk ends the project. Put code, CAD and the
  wiring diagram in a git repository from the first day, with [[Git LFS]] for the large files.
- **Knowledge in one head.** When the person who wired it leaves, the wiring knowledge leaves too.
  Write down how to power up and run the demo, and have someone else do it from the notes.
- **Staying stuck alone.** A problem that has eaten two evenings has usually been met before, by
  someone nearby. Ask then, not after two weeks; [people in Bonn](bonn.md#people) lists where.
- **Asking "it doesn't work".** Nobody can help with that. Post what you ran, what you expected,
  what happened, the log or plot, and your ROS 2 release, in the [[Robonn]] Discord or on
  [[Open Robotics Discourse]].

## Founding in Germany {#founding}

Bites [after the first build](steps/after.md#start-a-company), when it becomes a company. German
tech startups name bureaucracy (63%), sales (61%) and raising capital (52%) as their largest
challenges in [[Bitkom Startup Report 2025|Bitkom's 2025 survey]]. This is orientation, not legal
advice: [[enaCom — Uni Bonn Transfer Center|enaCom]] and the [[IHK Bonn/Rhein-Sieg|IHK]] advise
founders for free.

- **Building the product before talking to buyers.** Sales is the second-largest challenge German
  startups name, and a robot nobody asked for is the hardest kind to sell. Before writing a
  business plan, talk to twenty people who would pay: farmers, warehouse operators, the people
  who run a grid. Ask what they do today and what it costs them.
- **Registering the company before applying for a stipend.** For the
  [[EXIST-Gründungsstipendium|EXIST stipend]], the company must not exist yet when funding starts;
  for [[Gründungsstipendium.NRW — NRW.BANK page|Gründungsstipendium.NRW]], the application must
  come before the trade registration or the entry in the commercial register. Apply first, and
  found the company during the funding.
- **Founding a GbR without noticing.** Two people pursuing a business together form a GbR, a
  handshake is enough, and its partners are liable with their private assets
  ([[Gründerplattform — GbR|Gründerplattform]]). Sign no orders, contracts or sales as a team until
  a UG or GmbH exists, or do it knowing you are personally liable.
- **Equal shares, no vesting, nothing written.** A co-founder who leaves in month six keeps a third
  of the company, and the rest of the team can do nothing about it. Agree vesting before the
  notary appointment; four years with a one-year cliff are the
  [[Gründerplattform — vesting|usual terms]]. Moving GmbH shares later needs another notarised
  contract.
- **Assuming a founder who runs the GmbH is self-employed.** With three equal founders nobody holds
  half the shares, and a managing director can then count as an employee for social insurance
  unless the articles give them a full blocking minority. Have the status determined at the
  start, as the [[IHK Köln — managing directors and social insurance|IHK explains]], rather than
  meet back payments later.
- **Taking university work out without asking.** If the work came out of a job at the university,
  the law on employee inventions gives the university a claim to it, and
  [[Arbeitnehmererfindungsgesetz § 42|§ 42]] asks university inventors to tell the university,
  as a rule two months before publishing. Code and data from a research group can carry their
  own terms. Talk to enaCom before you found, not after.
- **Showing the invention before filing.** Europe has
  [[EU IP Helpdesk — patent grace period|no grace period]] for patents: your own video, talk,
  thesis or post before the filing date counts against novelty. A German utility model
  ([[Gebrauchsmustergesetz § 3|Gebrauchsmuster]]) allows six months for your own disclosures; a
  patent does not. If it might be patented, file before [step 6](steps/show.md).
- **Selling the first units before registering.** Electrical devices may be placed on the German
  market only once [[stiftung ear — WEEE registration|stiftung ear]] has issued a registration
  notice, batteries are registered there too, and anyone selling packaged goods must be in the
  [[LUCID packaging register]]. Registration takes weeks; start it before the first order, not
  after it.
- **Treating CE marking as a sticker.** [[CE marking]] stands for a risk assessment, a technical
  file and a declaration of conformity, and for machines the
  [[Machinery Regulation (EU) 2023/1230|Machinery Regulation]] applies from 20 January 2027.
  Design safety into version two, not onto the finished product; see
  [before you sell anything](steps/after.md#before-you-sell-anything).

## Where these come from {#sources}

The studies and field guides behind the ranking and the figures above. The founding rules are
linked where they are used.

- [[ROBUST: 221 bugs in ROS]]
- [[Interaction bugs in ROS]]
- [[Misconfigurations in ROS]]
- [[Challenges of robotics simulators]]
- [[Robotics questions on Stack Overflow]]
- [[What happened at the DARPA Robotics Challenge]]
- [[Game Manual 0 — rookie mistakes]]
- [[WPILib wiring best practices]]
- [[ArduPilot — diagnosing problems with logs]]
- [[LeRobot imitation learning guide]]
- [[LIBERO-Plus]]
- [[RoboEval]]
- [[Sim-to-real quadruped locomotion]]
- [[Leakage and the reproducibility crisis]]
- [[Bitkom Startup Report 2025]]
