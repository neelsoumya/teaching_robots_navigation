# Visual SLAM for a UAV in a Featureless Desert

**Course:** Autonomous Robot Navigation
**Topic:** Simultaneous Localization and Mapping (SLAM)

---

## Question

A fixed-wing UAV is flying a survey mission over a large, flat desert. The terrain is mostly uniform sand with very few rocks, no vegetation, no roads and no buildings. The UAV carries a downward-facing monocular camera, an IMU, a barometer and a GNSS receiver. Mission planners want it to run visual SLAM for navigation and mapping, and they warn that GNSS may be jammed for part of the flight.

![Downward-facing UAV camera view of a uniform, featureless 🐪 desert](images/featureless_desert.svg)

![image](images/desert.png)


*Figure 1. Typical view from the UAV's downward-facing camera: uniform sand with no distinctive corners, edges or landmarks.*

**(a)** Using what you saw in the webcam demo, explain why feature-based visual SLAM is likely to fail in this environment. Refer to feature detection, tracking and loop closure. *(6 marks)*

**(b)** Suggest two ways to keep the UAV localised without relying on GNSS. For each, say what it adds and what limitations it has. *(6 marks)*

**(c)** The UAV flies a large rectangular survey pattern and returns to its start point. Describe what happens to its pose estimate if it relies on odometry alone, and how a loop closure would help if one is detected. *(4 marks)*

**(d)** Propose one change to the flight plan or payload that would make visual SLAM more reliable here. Justify it. *(4 marks)*

**Total: 20 marks**

---

# Marking guide (for instructors)

## (a)

Good answers cover three points:

- **Detection:** few corners or gradients, so very few features, mostly sensor noise.
- **Tracking:** sand patches look alike, so matches are ambiguous (perceptual aliasing) and the median-flow estimate becomes unreliable. Lighting changes and shadows moving across the dunes can also create false features.
- **Loop closure:** repetitive texture means false matches, and revisiting a place gives few distinctive landmarks to recognise.

Strong answers also note that a high altitude makes the ground look even flatter and less textured.

## (b)

Accept any two sensible options, such as:

- **Visual-inertial odometry:** the IMU bridges gaps when vision drops out, but it drifts over time.
- **Barometer or altimeter, and an optical-flow sensor:** these bound altitude drift and give velocity, but accuracy depends on surface texture.
- **Sun or star tracker, or magnetometer:** good for heading, but affected by weather, time of day and magnetic interference.
- **Terrain-relative navigation or a pre-loaded satellite map:** this gives absolute fixes, but needs usable terrain features.
- **Lidar or radar altimetry:** this works without texture or light, but adds weight and power draw.
- **Artificial landmarks:** placed ground markers or beacons give strong, unambiguous features, but need setup in the field.

## (c)

Odometry error accumulates as drift, so the estimated end point will not match the start. The map shows duplicated or smeared structure, as in the demo with correction off. A detected loop closure adds a constraint that pulls the pose back and lets the map be corrected, for example by pose-graph optimisation. Look for students noting that a false loop closure can make things worse.

## (d)

Accept answers such as:

- Fly lower for finer ground texture, trading off coverage rate and battery.
- Use a higher-resolution camera or lens to pick up fine sand patterns.
- Add placed markers at known positions.
- Fly at a low sun angle, so shadows reveal dune texture.
- Add a second sensor, such as a stereo or thermal camera.

---

## Extension prompt (optional discussion)

"At what point would you stop trusting the SLAM output, and what should the UAV do?"

This leads into uncertainty estimation, covariance growth and fail-safe behaviour such as returning to the last confident position.
