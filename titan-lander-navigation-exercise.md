# Thought Exercise: "Fifteen Minutes of Light-Lag"

![Titan, Saturn's largest moon (illustration)](images/titan.svg)

*Titan, wrapped in its orange haze, with the thin blue detached haze layer at the limb. (Stylised illustration; see "Image credits" at the end for real mission photographs.)*

**The premise:** Your robot has landed. Earth cannot help it. Design its navigation from scratch, assuming no human can intervene in real time.

Europa and Titan are both good choices, and they stress navigation in very different ways, so you could split the class and compare at the end.

---

## The two environments

### Europa
- Surface of ice, probably jagged: spikes, ridges, fractures, and chaotic terrain
- Intense radiation that fries electronics and degrades sensors
- Very weak gravity (about 13% of Earth's), so wheels and legs get little traction and a bad hop can be a long one
- Almost no atmosphere, so no aerodynamic options and no wind
- Extreme cold, with a limited energy budget (no useful sunlight for a long-lived mission, so likely a battery or RTG)
- Possibly a one-shot landing with no do-overs

### Titan
- Thick, hazy atmosphere (1.5x Earth surface pressure), so orbital imaging and visual odometry are degraded by haze
- Methane lakes, dunes, icy bedrock, and cryovolcanic candidates
- Low gravity (about 14% of Earth's), but dense air, which makes flight viable (see NASA's Dragonfly rotorcraft)
- Slow, dim sunlight, about 1% of Earth's
- Liquid hydrocarbons that could swallow a wheeled rover

---

## The core constraints (give these to everyone)

1. **Communication delay:** one-way light time to Jupiter is roughly 35 to 52 minutes, and to Saturn roughly 70 to 90 minutes. A round trip means the robot cannot wait for confirmation before acting.
2. **No GPS and no magnetic compass.** Neither moon provides a usable global positioning or magnetic reference.
3. **Compute and power are scarce.** Think radiation-hardened processors, which are often decades behind consumer hardware.
4. **Failure is permanent.** One wrong move may end the mission.

---

## Stage 1: Define the mission (10 minutes)

Before any sensors, students must answer: *What is the robot trying to do?*

- Reach a specific site (a fracture, a plume vent, a dune field)?
- Cover as much area as possible?
- Survive as long as possible?

The navigation architecture should follow from this. A robot that must travel 200 m to a plume site has very different needs from one that must explore a kilometre-wide basin.

---

## Stage 2: Design the stack

Have teams make explicit design decisions in each layer and **defend the trade-offs**:

| Layer | Key question |
|---|---|
| **Locomotion** | Wheels, legs, treads, hopping, rotorcraft (Titan only), or something exotic like a snake or tensegrity robot? |
| **Sensing** | Stereo cameras, lidar, radar (works through Titan's haze), IMU, wheel encoders, contact sensors? Which survive the radiation or cold? |
| **Localization** | Visual odometry, inertial dead-reckoning, matching against orbital maps, sun or star tracking? How does error accumulate? |
| **Mapping** | Local hazard map only, or a persistent global map? How much memory can you afford? |
| **Planning** | Reactive avoidance, or deliberate path planning (A*, D*, RRT)? How much compute per decision? |
| **Fault handling** | What does the robot do when confused, stuck, or tilting? |

---

## Stage 3: The twist questions

Introduce these mid-exercise to force students to revisit assumptions:

1. **"Your orbital map has 5 m resolution, but a 30 cm rock can kill you."** How does the robot handle hazards smaller than its map?
2. **"Your wheels are slipping and odometry says you've moved 3 m. You moved 1 m."** How does the robot detect and recover from this without ground truth?
3. **"The camera is saturated by radiation noise for 20% of frames."** Which part of your system degrades gracefully, and which one fails outright?
4. **"The robot can't tell if the surface ahead is firm ice, loose regolith, or a hydrocarbon slush."** How might it probe terrain it cannot classify visually?
5. **"You have 40 minutes of battery per day."** What is the navigation policy: move fast and risky, or slow and careful?
6. **"Mission control sends a new target, but by the time it arrives, the robot has already moved."** How should plans be updated safely?

---

## Stage 4: The deeper discussion

Wrap up with the questions that tend to produce the best debate:

- **How much autonomy should we trust?** Real missions like Mars rovers are conservative by design. When is it right to accept more risk for more science?
- **Should the robot learn on the fly?** Machine learning could adapt to unknown terrain, but it is harder to verify. What would you do about a policy you cannot fully certify before launch?
- **Is a single robot the right architecture at all?** What about a swarm of cheap, disposable units, or a lander paired with a drone?
- **What counts as "knowing where you are"?** On a body with no maps beyond orbital imagery, localization is partly a philosophical question about what the robot needs to know to act safely.

---

## Deliverable suggestions

- **Individual:** a one-page design rationale with a block diagram of the navigation stack.
- **Group:** a 5-minute "design review" pitch to the rest of the class, who act as a skeptical mission review board.
- **Extension:** simulate a simplified version in Gazebo, a grid-world, or an existing planetary-terrain dataset.

---

## Tips for facilitation

- **Split the class** into Europa and Titan teams, then have them swap and critique each other's designs. The surprise is usually how little transfers directly.
- **Ask students to name their biggest assumption** and what happens if it is wrong.
- **Point to real references:** NASA's Dragonfly (Titan), the Europa Lander concept studies, and the Mars rover autonomy systems (AutoNav, AEGIS) offer good case studies of real trade-offs.

---

## Image credits

`images/titan.svg` is an original stylised illustration created for this handout and may be used freely. For real photographs, NASA/JPL-Caltech/Space Science Institute Cassini images of Titan are generally free to use with credit; download one into the `images/` folder and swap the path in the image line at the top of this file.
