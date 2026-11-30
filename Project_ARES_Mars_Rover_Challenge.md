# Project ARES: Designing an Autonomous Mars Rover
## A classroom challenge in Braitenberg vehicles, dead reckoning, landmark detection and SLAM

**Suggested duration:** 2 hours  
**Format:** Teams of 3–5 students  
**Level:** Undergraduate robotics / autonomous systems  
**Deliverable:** A navigation architecture, sensor budget, route plan and short design defence

> **Teaching aim:** Students should reason about how a robot estimates where it is, represents its surroundings, chooses where to go, and responds when sensors or assumptions fail.

![Perseverance rover on Mars](https://www.donanimhaber.com/images/images/haber/202521/src/nasa-nin-mars-gezgini-kendi-gps-ine-kavustu202521_0.jpg)

*Illustrative Mars rover photograph. For a NASA example of autonomous driving, see [Perseverance's AutoNav demonstration](https://science.nasa.gov/photojournal/perseverances-autonav-leads-the-way/).*

---

## 1. The mission scenario

Your team has been selected to design a small autonomous rover for an unexplored region of Mars. The rover has landed approximately 2 km from a scientifically interesting location. It must travel to the target, collect a soil sample, and return safely to its landing station.

The rover cannot rely on GPS. Its terrain is rocky and uneven; wheel slip makes odometry unreliable; dust can reduce camera visibility; and communication delays make continuous remote control impractical.

**Your task:** Design an autonomous navigation system that completes the mission safely while managing uncertainty, energy and risk.

### Environmental challenges

- No GPS.
- Craters and steep slopes must be avoided.
- Boulder fields require local obstacle avoidance.
- Sand dunes may cause wheel slip.
- Dust may degrade camera observations.
- Similar-looking rocks may cause landmark data-association errors.
- Battery energy is limited.
- Communication with Earth is delayed.

## 2. Fictional mission map

![Fictional Mars mission map](images/mars_mission_map.svg)

The map is a teaching schematic, not a real Mars map. Students should plan a route from the landing/return station to the scientific target and back. The crater, boulder field and rock formations provide hazards and candidate landmarks.

| Feature | Challenge or role |
|---|---|
| Landing site | Initial known position and return destination |
| Large crater | Hazard; avoid |
| Boulder field | Requires obstacle detection and local replanning |
| Sand dunes | Risk of wheel slip and uncertain motion |
| Rock formation A | Candidate landmark |
| Rock formation B | Candidate landmark |
| Scientific target | Destination for sample collection |
| Return station | Final destination |

## 3. Hardware selection challenge

Each team receives **20 engineering credits**. Choose a sensor and justify its contribution and limitations.

| Component | Cost | Main use | Limitation |
|---|---:|---|---|
| Wheel encoders | 2 | Wheel odometry / dead reckoning | Slip and wheel-radius errors |
| IMU (gyro + accelerometer) | 3 | Rotation and acceleration estimates | Bias and drift |
| Monocular camera | 3 | Visual features and landmarks | Scale/depth ambiguity; lighting/dust |
| Stereo camera | 5 | Depth and 3D terrain | Calibration and visibility |
| LiDAR | 6 | Range sensing and mapping | Power, mass and hardware cost |
| Sun sensor | 2 | Coarse heading reference | Clouds/dust and limited precision |

**Design question:** Which combination gives the best trade-off between cost, reliability, power and capability? A sensor is not useful merely because it is available: explain how its measurements enter the navigation system.

## 4. Four navigation approaches

### A. Braitenberg vehicles: reactive navigation

![Braitenberg-style reactive sensor-motor diagram](images/braitenberg_vehicle.svg)

A Braitenberg vehicle connects sensor outputs directly to motor commands. With suitable crossed or uncrossed connections, a robot can turn toward or away from a stimulus without building a map or planning a route.

For a simple obstacle-avoidance behaviour, students can use left and right proximity measurements to alter the wheel speeds. The exact sign and wiring should be tested: different excitatory/inhibitory and crossed/uncrossed connections produce different behaviours.

**Challenge:** Can a purely reactive vehicle complete the entire Mars mission?

Expected discussion:
- It can respond quickly to nearby obstacles.
- It does not need a global map.
- It has no inherent representation of its global position.
- It may oscillate, loop, or become trapped in a local minimum.
- It cannot by itself guarantee that it reaches a distant target and returns.

**Teaching distinction:** Braitenberg vehicles are a simple reactive control idea, not a localisation or mapping algorithm.

### B. Dead reckoning: estimating motion from wheel encoders

For a differential-drive robot, a simple planar odometry model is:

\[
\Delta s = \frac{\Delta s_R+\Delta s_L}{2}
\]

\[
\Delta\theta = \frac{\Delta s_R-\Delta s_L}{b}
\]

where \(\Delta s_R\) and \(\Delta s_L\) are right and left wheel displacements, and \(b\) is the distance between the wheels.

A first-order pose update is:

\[
x_{t+1}=x_t+\Delta s\cos(\theta_t)
\]

\[
y_{t+1}=y_t+\Delta s\sin(\theta_t)
\]

\[
\theta_{t+1}=\theta_t+\Delta\theta
\]

**Challenge:** Simulate a 100 m drive with 5% wheel slip. How far might the estimated position drift? What happens if the rover turns repeatedly?

Key point: dead reckoning integrates motion estimates, so small errors accumulate. Real rover mobility is more complex than an ideal differential-drive model; these equations are a classroom approximation.

### C. Landmark detection: correcting position

![Curiosity navigation camera view of Martian terrain](https://d9-wret.s3.us-west-2.amazonaws.com/assets/palladium/production/s3fs-public/media/images/https%20__mars.nasa_.gov_msl-raw-images_proj_msl_redops_ods_surface_sol_03556_opgs_edr_ncam_NLB_713179596EDR_F0962470NCAM00257M__2.JPG)

The rover can recognise distinctive environmental features: a crater rim, a distinctive rock, or a distant geological formation. If a landmark's map position is known, observing it can constrain the rover's pose.

Suppose the rover's dead-reckoned estimate is \((45,30)\), but a landmark observation suggests it is nearer \((40,27)\). The system should combine the prediction and observation according to their uncertainty rather than blindly replacing one with the other.

**Challenge:** How can the rover decide whether a newly observed rock is the same landmark seen earlier?

Introduce **data association**:
- Appearance and visual descriptors.
- Relative bearing and estimated distance.
- Geometric consistency with other landmarks.
- Confidence and uncertainty.
- Risk of confusing two similar rocks.

### D. SLAM: simultaneous localisation and mapping

![Example LiDAR SLAM occupancy-grid map](https://yingnanwang.com/assets/img/blog/slam.jpg)

SLAM means **Simultaneous Localisation and Mapping**. The robot estimates its own pose while constructing or updating a map of an initially unknown environment. These estimates are coupled: better pose estimates improve the map, and a better map can improve pose estimates.

Students should consider an occupancy grid with:
- Unknown cells.
- Free cells.
- Occupied cells.
- Uncertain cells.

They can also consider feature/landmark-based SLAM.

**Challenge:** The rover recognises a previously visited rock formation and realises it has returned to a known place. This is a **loop closure** event, which can help correct accumulated drift.

---

## 5. Mission specification

| Parameter | Requirement |
|---|---:|
| Total planned mission distance | Up to 2 km (outbound and return route combined for this exercise) |
| Battery capacity | 100 energy units |
| Sensor budget | 20 engineering credits |
| Mission time | 8 hours |
| Landmark objective | Identify at least 3 landmarks |
| Science objective | Reach the target and collect a sample |
| Return objective | Return to the landing station |
| Safety objective | Avoid crater and high-risk terrain |

### Unexpected events

Introduce one or two events halfway through the exercise. Teams must explain how their robot detects the problem, updates its belief about the world, and changes its plan.

| Event | Required response |
|---|---|
| Wheel slip | Increase odometry uncertainty; use other observations to correct pose |
| Dust storm | Reduce trust in camera observations; use other sensors or wait |
| Landmark obscured | Continue with uncertainty-aware navigation; seek another feature |
| Battery drops to 30% | Re-plan; prioritise safe return over optional science |
| Previously visited area | Attempt landmark re-identification / loop closure |
| New obstacle | Update local map and re-plan locally |

## 6. Suggested hybrid navigation architecture

![Hybrid Mars rover navigation architecture](images/hybrid_navigation_architecture.svg)

A plausible design combines:
1. **Sensors:** stereo cameras, IMU, wheel encoders and optionally LiDAR.
2. **Perception:** obstacle detection, landmark recognition and terrain classification.
3. **State estimation:** wheel odometry, inertial measurements, visual odometry and (if chosen) SLAM.
4. **World model:** local/global map, rover pose and uncertainty.
5. **Planning:** A*, D* or another route planner, with energy and risk costs.
6. **Motion control:** wheel control plus fast reactive obstacle avoidance.

Braitenberg-style behaviours can be used as a low-level reactive component. They do not replace mapping, localisation or mission planning.

## 7. Does NASA use SLAM on Mars rovers?

The careful answer is: **Mars rovers use several techniques closely related to SLAM, but it is misleading to say that every operational rover simply runs a conventional full-SLAM system.**

Rovers have used wheel odometry, visual odometry, stereo vision, local terrain mapping, hazard detection and autonomous navigation. Their systems have also relied on orbital maps and human-in-the-loop route planning in different ways.

### Examples

#### Curiosity

Curiosity uses wheel odometry and visual odometry, among other mobility technologies. Visual odometry tracks terrain features between images and helps estimate actual rover motion, including wheel slip.

#### Spirit and Opportunity

NASA/JPL describes their autonomous navigation as using stereo vision and GESTALT (Grid-based Estimation of Surface Traversability Applied to Local Terrain) for local terrain assessment, together with visual odometry to estimate slip.

#### Perseverance

Perseverance uses AutoNav for autonomous obstacle avoidance and route execution. In February 2026, NASA reported the successful use of **Mars Global Localization**: the rover matched a panoramic view from its navigation cameras against orbital imagery to estimate its global position. NASA reported an accuracy of approximately 25 cm in that demonstration.

This is global map-based localisation, not by itself conventional SLAM: the rover is matching observations to an existing orbital map. It complements visual odometry and autonomous navigation.

### Distinguish these concepts

| Technique | Question answered |
|---|---|
| Dead reckoning / wheel odometry | How far do wheel and motion measurements suggest I have moved? |
| Visual odometry | How much have I moved relative to visual features in successive images? |
| Visual SLAM | Where am I, and what does the environment map look like, simultaneously? |
| Global localisation | Where am I relative to an existing global map? |
| Local terrain mapping | Which nearby areas are traversable or hazardous? |

**A strong design question for students:** Do we need full SLAM for this mission, or would visual odometry, local terrain mapping and global landmark/map matching be sufficient? Ask them to defend their answer against the mission's terrain, uncertainty, energy and computing constraints.

## 8. Two-hour classroom plan

| Time | Activity |
|---|---|
| 0–15 min | Introduce the Mars exploration mission |
| 15–30 min | Select hardware and sensors |
| 30–45 min | Design a Braitenberg reactive controller |
| 45–60 min | Implement or calculate dead reckoning |
| 60–75 min | Introduce landmark detection and localisation |
| 75–95 min | Design SLAM / mapping and path-planning architecture |
| 95–110 min | Introduce unexpected events and test robustness |
| 110–120 min | Team presentations and discussion |

## 9. Assessment rubric

| Criterion | Marks |
|---|---:|
| Sensor and hardware selection | 10 |
| Reactive navigation | 15 |
| Dead reckoning and localisation | 15 |
| Landmark detection and data association | 15 |
| SLAM and mapping strategy | 20 |
| Energy-aware path planning | 15 |
| Robustness and design justification | 10 |
| **Total** | **100** |

## 10. Competitive extension

Assign each team a different architecture:

- **Team A:** Braitenberg reactive navigation only.
- **Team B:** Dead reckoning + obstacle avoidance.
- **Team C:** Dead reckoning + landmark-based localisation.
- **Team D:** SLAM + global path planning.
- **Team E:** Hybrid architecture combining the approaches.

Compare:
- Distance travelled.
- Number of collisions.
- Final localisation error.
- Battery consumption.
- Mission completion time.
- Whether the rover returned safely.

The most sophisticated architecture need not win. A full SLAM system may require more computation and energy, while a reactive robot may avoid obstacles well but fail to reach its destination.

## 11. Final discussion prompt

> **If you were designing a Mars rover today, would you choose a purely reactive Braitenberg vehicle, a deliberative SLAM-based robot, or a hybrid architecture? How would you justify your decision given the constraints of Mars?**

The central lesson is that autonomous navigation is not simply obstacle avoidance. It requires balancing perception, localisation, planning, uncertainty, energy consumption and safety.

---

## 12. Further reading and image credits

1. NASA/JPL, [Perseverance's AutoNav Leads the Way](https://science.nasa.gov/photojournal/perseverances-autonav-leads-the-way/) (2023).
2. NASA/JPL, [Mars Global Localization Pinpoints Perseverance's Location](https://science.nasa.gov/photojournal/mars-global-localization-pinpoints-perseverances-location/) (2026).
3. NASA/JPL, [Perseverance completes first AI-planned drive on Mars](https://www.nasa.gov/centers-and-facilities/jpl/nasas-perseverance-rover-completes-first-ai-planned-drive-on-mars/) (2026).
4. JPL Robotics, [Mars Exploration Rover Surface Navigation](https://robotics.jpl.nasa.gov/what-we-do/flight-projects/mars-exploration-rovers/surface-navigation/).
5. NASA/JPL, [Perseverance's First AutoNav Drive](https://science.nasa.gov/photojournal/perseverances-first-autonav-drive/) (2021).

**Image notes:** The mission map, Braitenberg schematic and architecture diagram in this pack are original teaching illustrations. The Curiosity terrain photograph is hosted by the US Geological Survey. The SLAM occupancy-grid illustration is hosted by Yingnan Wang. The Perseverance rover image is linked to its host page. Check the relevant source's reuse terms and retain attribution when redistributing images. NASA/JPL images generally carry credit information on their source pages.
