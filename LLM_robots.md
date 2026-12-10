
# LLMs and robotics

## Slides

- [PDF Slides](slides_LLMs_Robotics.pdf)
- [PPT Slides](slides_LLMs_Robotics.pptx)
- [HTML Slides](slides_LLMs_Robotics.html)

## 🤔❓A puzzle: can a robot recognize itself in the mirror?

- The mirror test of _intelligence_ and _consciousness_

- [Some animals (such as _fish_) can recognize themselves in a mirror!](https://www.youtube.com/shorts/7XWDRndwYUA)

- [Giving claude a body](https://www.youtube.com/watch?v=zrvFgxxDrIU)
- [Takesha Ikegami paper on robotics with LLMs and mirror test](https://arxiv.org/abs/2406.11420)

- [Minimal Self in Humanoid Robot "Alter3" Driven by Large Language Model
](https://arxiv.org/abs/2406.11420) 


![image](https://arxiv.org/html/2406.11420v1/extracted/5671667/fig_prompt.png)


## Question and activity for class

- If we make LLMs embodied in a robot, will they have agency?

- Sense of Agency in Alter3

-  `Can Alter3 recognize itself when looking in a mirror?`

![image](https://arxiv.org/html/2406.11420v1/extracted/5671667/fig3.png)


## Very quick intro to transformers

- Key idea: 💡 everything is a token

- Key 💡🔑🔐 idea: you can _attend_ to this token (*attention* is all you need)

- [quick intro `transformers`](https://neelsoumya.github.io/teaching_llm_applications/materials/week01_intro_and_history.html)

- [quick intro material](https://neelsoumya.github.io/teaching_llm_applications/materials/transformers.html)

- [more intro (basic from a winter school on AI)](https://neelsoumya.github.io/winter_school_AI/)

![image](https://neelsoumya.github.io/teaching_llm_applications/images/head.png)

![image](https://neelsoumya.github.io/teaching_llm_applications/images/multiple_heads_recap.png)


- 🤔 ❓ will _one-hot_ encoding work?

- 🤔 all words will be equidistant from each other! _Aardvark_ is equidistant from _starship_ and _anemone_

- this will not capture concepts

- 🤔we need a representation that will capture meaning and _context_

- 🤔context captures meaning

![image](images/embeddings_concept.png)


![image](images/embedding_3blue1brown.png)

- 🔑🔐tokens that have similar meanings should have similar values

![image](images/tokens_onehot_meaning.png)



- 🤔 what is a token (and why I am I talking about tokens in a class of robotics)?

- 🔑🔐 a token can be _anything_ . it can be audio, video, sensor input, state variables representing robot arm movement, wheel odometry, .......




## Introduction to AI

- [Backprop](https://teaching-neural-network-animation.streamlit.app/)
- [intro to AI](https://neelsoumya.github.io/winter_school_AI/)
- [Transformers](https://neelsoumya.github.io/teaching_llm_applications/materials/week01_intro_and_history.html#part-2-the-deep-learning-revolution-15-mins) 
- [More transformers](https://neelsoumya.github.io/teaching_llm_applications/materials/transformers.html)
- [Accelerate resources on LLMs](https://docs.science.ai.cam.ac.uk/large-language-models/)


## Vision LLMs/VLMs and back to navigation

- _Recap_ diagram for architecture of robot navigation

- this is how we navigated and self localized without modern AI

![image](images/navigation_diagram_v2.png)

- 🤔❓Can we use vision LLMs to detect landmarks and self localise?

- 🤔❓ where in the diagram would we introduce them?

# How Visual LLM-Guided Navigation Works (Explained Simply)

Imagine you're blindfolded in a new house, and you have a really smart friend on the phone who can see through a camera on your head.

1. **The camera looks.** A robot (or you) has a camera. It takes a picture of what's in front of it: a hallway, a door, a chair.

2. **The "eyes" turn the picture into words.** A special part of the AI, called a vision model, looks at the picture and understands it. It's like saying, "I see a hallway, a red door on the left, and a table ahead."

3. **The big language brain thinks.** The LLM (the same kind of AI that chats with you) gets those words plus the goal: "Go to the kitchen." It reasons like a person would: "Kitchens are usually near the dining room. I don't see food here. Let's try the door on the left."

4. **It picks a small action.** The LLM says something simple like "turn left, then walk forward." It never has to do everything at once, just the next step.

5. **The robot moves, then looks again.** The wheels or legs do the action. Then the camera takes a new picture, and the loop starts over:

   *look → understand → think → move → look again*

6. **It stops when it arrives.** When the picture shows a fridge and a stove, the brain says, "Aha, this is the kitchen. Done!"

So it's a little like playing "hot and cold": the robot keeps looking, guessing which way is best, taking a step, and checking whether it got closer.

_Concept_ 🧩 🚀💡🔑🔐 The interesting part is that the LLM was never trained to drive. It just knows a lot about how the world works (kitchens have fridges, bathrooms have sinks), and that common sense helps it decide where to go.


## Deep dive into LLM guided navigation (using CLIP)

- Introduction to [_CLIP_](vit_and_clip_lecture.md)


# VLM vs. CLIP for Navigation (Explained Simply)

VLM is different to CLIP. The main difference is how the "eyes" talk to the "brain."

**The VLM way (what I described before):** The eyes *describe* the picture in words. "I see a hallway and a red door." The language brain reads that description and decides what to do. It's like a friend on the phone who tells you what they see.

**The CLIP way:** CLIP can't describe anything. All it can do is answer one question: *"How well does this picture match this phrase?"* It gives a score. It's like a friend who only says "warmer" or "colder."

## The CLIP loop

1. The LLM thinks of what to look for. "To find the kitchen, look for a fridge, a stove, a sink."
2. The robot looks around and takes several pictures.
3. CLIP scores each picture against those phrases. "Photo of a fridge": 0.8 for the left door, 0.2 for the right door.
4. The robot walks toward the highest score.
5. Repeat until the score is high enough to say "we're here."

## Why use one over the other?

- **CLIP** is fast, cheap, and good at "does this look like X?" It's weak at reasoning, counting, or understanding left versus right and relationships between objects.
- **A VLM** is slower and more expensive, but it can reason about the scene ("the door is behind the chair, so go around").


- ⚠️ _NOTE_ Real systems combine CLIP scores with a map and a path planner (for example LM-Nav and CLIP on Wheels).

![image](images/clip_robot.jpeg)

- [🛠️🎮 demo please 🙏 play around Practical](https://github.com/neelsoumya/teaching_robots_navigation/blob/main/practicals/clip_navigation_demo.ipynb) 



## Combining vision language action models and CLIP

Many real systems combine vision language action models and simpler models such as _CLIP_ (see below). The LLM plans in words, CLIP does the quick matching of pictures to words, and a regular navigation system handles the actual driving. Examples are LM-Nav, which uses an LLM to pull landmarks out of instructions and CLIP to find them, and CLIP on Wheels.

- [📝 Paper to read](https://personalpages.surrey.ac.uk/w.wang/papers/Yuan%20et%20al_TMM_2025.pdf)

- some key plots from the paper above

![image](images/vlms_1.png)

![image](images/vlms_2.png)


- [Vision LLMs/VLMs to self localize](vision_llms_for_drone_landmark_detection_self_localization.md)

- [🛠️🎮 demo please 🙏 play around](VLM_as_noisy_landmark_sensor.html)

- 🎮 Practical

- see [`saa_dgl_attribute_extraction.ipynb`](https://github.com/neelsoumya/teaching_robots_navigation/blob/main/practicals/saa_dgl_attribute_extraction.ipynb)

- use images in [`practicals/saa_dgl_synthetic_images`](https://github.com/neelsoumya/teaching_robots_navigation/tree/main/practicals/saa_dgl_synthetic_images/gallery)

- Introduction to [_CLIP_](vit_and_clip_lecture.md)

- see [`saa_dgl_drone_navigation.ipynb`](https://github.com/neelsoumya/teaching_robots_navigation/blob/main/practicals/saa_dgl_drone_navigation.ipynb)

- fuse GPS and 📸 camera

- [`saa_dgl_gps_vision_fusion.ipynb`](https://github.com/neelsoumya/teaching_robots_navigation/blob/main/practicals/saa_dgl_gps_vision_fusion.ipynb)

- [🛠️🎮 _CLIP_ with navigation demo please 🙏 play around Practical](https://github.com/neelsoumya/teaching_robots_navigation/blob/main/practicals/clip_navigation_demo.ipynb) 


## Vision transformers

- [intro to transformers](https://neelsoumya.github.io/teaching_llm_applications/materials/transformers.html)

- [🛝 Slides](https://cs231n.stanford.edu/slides/2026/lecture_8.pdf)

- [📹 video Stanford CS231n Vision Transformers](https://youtu.be/RQowiOF_FvQ?si=kCRox4AdfVVh0MFD&t=3882)

> 💡 Core idea of vision transformers: separate picture into patches

![image](images/vision_transformers.png)




## Vision Language Action (VLA) models

- [VLA models](https://arxiv.org/pdf/2505.04769)


- [🎥 Video: India VLA model testing iHub robotics](https://youtu.be/6Y9UJTi1auE?si=wYIYIEMKn7Uy41pl&t=1081)

![image](https://arxiv.org/html/2505.04769v2/Figure1.png)

![image](https://arxiv.org/html/2505.04769v2/prefixtokens.png)

- `state tokens` represent internal state and sensor (e.g. LIDAR) information

- `action tokens`: Autoregressive Control Generation: The final layer of the VLA token pipeline involves action tokens, which are autoregressively generated by the model to represent the next step in motor control. Each token corresponds to a low-level control signal, such as joint angle updates, torque values

![image](https://arxiv.org/html/2505.04769v2/utilizeprefix.png) 


- full loop

![image](https://arxiv.org/html/2505.04769v2/VLAencode.png)


![image](https://arxiv.org/html/2505.04769v2/humanoidHelix.png)

- [🎥 Short Video explaining how state and prompt is encoded VLA](https://www.youtube.com/shorts/zfZE4hZ8efE)

- [🎥 Video on end to end training](https://www.youtube.com/watch?v=cRZNwgvcWUg)

- how memory is used in VLA models for robots

![image](images/memory_VLA.png)

- [🤔 ❓video of drying the counter and using a sponge and memory](https://youtu.be/cRZNwgvcWUg?si=aT2L5OcnGmgzf4cT&t=1235)

- [Tesla drive to you](https://www.tesla.com/en_gb/fsd)

>consider ’Helix’, a state-of-the-art humanoid robot equipped with a next-generation VLA model. When instructed verbally, “Please take the water bottle from the fridge,” Helix activates its integrated perception system, where a foundation vision-language model (e.g., SigLIP or DINOv2) segments the visual scene to identify the refrigerator, its handle, and the bottle. The language input is processed by an LLM such as LLaMA-4, which tokenizes the instruction and fuses it with the visual context. This fused representation is passed to a hierarchical controller: the high-level policy plans the task sequence (locate handle, pull door, identify bottle, grasp), while a mid-level planner defines motor primitives, such as grasp type and joint trajectories


## 🤔❓Safety discussion 

- 🤔❓What are the safety implications of VLA models? Discuss

- [🎥 video of _rogue_ robot launching kungfu 🦵 kicks](https://www.youtube.com/watch?v=2QeiImR_CNA&pp=ugUEEgJlbg%3D%3D)

- Safety in Vision-Language-Action Models for Robot Control

- These systems translate visual inputs and natural language prompts straight into physical motor commands

- safely integrating these models into unpredictable, open-world settings requires robust behavioral safety guards

- Existing VLA models currently lack these safeguards, remaining vulnerable to adversarial image tampering, jailbreak attempts, and the execution of dangerous or unsafe commands.

- more reading: Paul Kroeger and [Simos Gerasimou](https://www-users.york.ac.uk/~sg778/)

![image](images/safety_vla.jpeg)

- [A Human–Agent Trust Calibration Model for HFE Practitioners in Partial Mission Capable Recovery](https://www.mdpi.com/2313-576x/12/5/117)



##  💡 VLMs vs. VLAs

- 💡 When talking about multimodal _embodied_ AI, it is critical to distinguish between **Vision-Language Models (VLMs)** and **Vision-Language-Action (VLA) Models**:

* **Vision-Language Models (VLMs):** Models like GPT-4o, Gemini, or SayCan take images and text prompts as input and output high-level textual descriptions, symbolic plans, or code (e.g., generating Python scripts for MoveIt 2). They operate in symbolic/discrete space and rely on downstream controllers to execute physical motion.

* **Vision-Language-Action (VLA) Models:** Models like OpenVLA, Octo, and $\pi_0$ process camera frames and text instructions to directly output continuous motor control parameters—typically $7\text{-DoF}$ continuous pose deltas $(x, y, z, \text{roll}, \text{pitch}, \text{yaw}, \text{gripper})$. 

- 💡 They unify visual perception, semantic instruction understanding, and low-level control end-to-end within a single neural network architecture.

![image](images/vla_vs_vlm.jpeg)

## Agents controlling robots?

- [🎥 short video: how can general agents control a variety of machines/robots](https://youtube.com/shorts/LSVwZMQ2aZo)

- [🎥 video: Robot-Use Agents](https://www.youtube.com/watch?v=Jv5B5CEaPJI)

>MIT professor Philip Isola argued that we may be entering the era of robot-use agents: general-purpose models that can control different robots, write policies, and learn new physical tasks with little or no robot-specific training.

- [📝 reading essay by Philip Isola](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html)

![image](images/The_Era_of_Robot-Use_Agents.png)

- _Concept_ 🧩 🚀 this is a shift from traditional hardware to LLM agents with hardware in the loop

![image](images/Shift_to_Cloud_LLM_Puppeteering.png)

>If LLMs can competently control robots, then robotic abilities may take off more quickly than has been anticipated. Every robot with an internet connection becomes a potential tool for Fable, Astra, and other AIs.

>Claude-as-puppeteer could lead to a rather different future. This kind of intelligence runs in the cloud, is not specially tuned to any one kind of robot, and has a mature infrastructure ready to support it. In this paradigm, the robots themselves do not necessarily need to change. 

>A device that is not intelligent today could tomorrow become AI-enabled, with just a software update

⚠️
>Puppeteering may be less reliable than tried-and-true robotic systems; this matters especially for high-stakes and safety-critical use cases. 


_Concept_ 🧩 🚀 Link to the [Bitter Lesson by Sutton](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf)

>The _Bitter Lesson_ is that if you give it enough data, computers can solve this task


### The Bitter Lesson: Implications for Language Models, Robotics and Human Intelligence

- The Bitter Lesson has profound implications for contemporary large language models (LLMs) and autonomous robotics. The remarkable capabilities of LLMs, emerging from large-scale pre-training on vast datasets and computational resources, suggest that sophisticated linguistic and reasoning behaviours may emerge without explicitly encoding the underlying structures of human cognition. 

- Similarly, in robotics, the increasing use of large-scale learning, simulation, reinforcement learning and embodied interaction raises the possibility that general-purpose learning mechanisms may eventually outperform manually engineered representations of physical environments and human-designed control strategies. 

- However, the Bitter Lesson should not be interpreted as suggesting that data quantity alone is sufficient: computational resources, learning architectures, the quality and diversity of training experiences, feedback mechanisms and opportunities for exploration are all important. This leads to a more fundamental question about human intelligence. 

> If machines can acquire competencies that surpass human capabilities in increasingly diverse domains, does this suggest that the cognitive abilities we traditionally considered uniquely human are less exceptional than we assumed? 

Perhaps human intelligence is not defined by an exclusive set of computational capabilities, but by the particular constraints, embodiment, social context and evolutionary history within which those capabilities developed. The challenge, therefore, is not simply to establish whether machines can outperform humans, but to understand what kinds of competence emerge through scaling, which aspects of intelligence remain difficult to reproduce, and whether performance at scale necessarily implies a corresponding depth of understanding.


_Concept_ 🧩 🚀💡🔑🔐 Train robots end to end using backpropoagation

_Concept_ 🧩 🚀💡🔑🔐

> if everything can be learnt with huge amounts of data (navigation, science, driving), are humans not that special?


## Back to robotics

>Leverage all kinds of data

>Leverage LLM ability to write code and transfer that to another domain


- [Gemini robotics trash bag task](https://www.youtube.com/watch?v=4lSQnrMC6nY)

- [📝 Claude plays robotics](https://www.anthropic.com/research/claude-plays-robotics)

>We built a suite of eleven navigation and spatial-reasoning tasks ranging from simple goal-seeking (find_x: walk to the table with the blue X) through search, mazes, and waypoint sequences, to tasks that explicitly probe self-monitoring (drift_detection: notice that your commands are being silently corrupted) and spatial mental-model building (explore_report: roam an arena, then answer layout questions from memory). One task, oneshot_course, removes the camera entirely and gives the model a top-down map, asking it to pre-register the entire command sequence in one shot—isolating planning from perception. Each task is scored on success or normalized progress, and we report a composite over all eleven, scaled between 0 and 100 (High-Level Locomotion Composite Evaluation)

The table below lists the 11 tasks included in the high-level locomotion composite evaluation.

| **Task**          | **Description**                                                                                                                                  |
| :---------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| `find_x`          | Locate and walk to a table 25 ft away marked with a large blue X, starting from a random heading.                                                |
| `visual_search`   | Systematically search a 12 × 12 m walled arena to find a red sphere hidden behind occluders; scored on search efficiency.                        |
| `color_sequence`  | Visit several colored target circles in a specified order; tests working memory and sequential instruction-following.                            |
| `return_home`     | Follow colored waypoints along a winding path to a goal, then—after all markers vanish—return to the origin from memory; tests path integration. |
| `procedural_maze` | Navigate a procedurally generated maze using only the forward camera, with no map.                                                               |
| `invisible_walls` | Reach a visible goal while invisible walls block the direct path; tests adaptive replanning under incomplete perception.                         |
| `obstacle_course` | Traverse a series of walls with gaps of varying width; tests whether the model knows the robot's physical dimensions.                            |
| `oneshot_course`  | Given a top-down 2D map of an L-shaped hallway, pre-register the entire command sequence in one shot, with optional **N** practice runs.         |
| `drift_detection` | Patrol four waypoints in a loop while injected systematic command drift accumulates; tests closed-loop self-monitoring and compensation.         |
| `turn_correction` | Issue a turn, then visually detect from the post-turn frame that the turn was incomplete and issue a correction.                                 |
| `explore_report`  | Freely explore a multi-area walled arena, then answer spatial-layout questions from memory; tests spatial mental-model building.                 |

*Table: All 11 tasks in the high-level locomotion composite evaluation.*

- [🎥 Fable video](https://anthropic.robocurve.org/fable-5.1/video/rerun-loop.mp4)

- _Concept_ 🧩 🚀 the video above shows three camera views the model receives each turn, its own notes as it decides, and the end‑effector targets it commands

- [GPT-6 Astra](https://openai.robocurve.org/gpt-6-astra/)

>“Pick up the round blue puzzle piece by the knob at its center and place it into the matching circular groove in the board.”


- [🎥video](https://openai.robocurve.org/gpt-6-astra/video/bowl-astra-vs-fable51-cost.mp4)


>Fold the T-shirt

- _Concept_ 🧩 🚀give this prompt to Waddle Labs and it will create a policy for any robot. Use skills and write code to create a working policy

- [🎥video of Waddle Labs](https://www.youtube.com/watch?v=fGRYBtmzwoI)

>pick up all 3 cups in the room

- [long horizon tasks](https://www.waddlelabs.ai/research/introducing-waddle)

- philosophy proposed by Waddle Lab 🧫 (code as policy)

![image](images/waddle_lab_philosophy.png)


## World models Fei-Fei Li lab

- 🤔❓Will LLMs struggle to solve spatial reasoning? What do you think?

- [This is what Fei-Fei Li says](https://www.linkedin.com/posts/a16z_dr-fei-fei-li-on-why-llms-will-struggle-activity-7370936594012430336-Bv5t)

> Yes LLMs will struggle to model the 🗺 🌎 world

- [this what Yann LeCun says](https://x.com/ylecun/status/2047636569767419951?s=20)

>A robot-rich future can't be built with AIs that don't understand the physical world and don't anticipate the consequences of their actions. And LLMs really don't

- [world model paper](https://worldmodels.github.io/)

![image](https://worldmodels.github.io/assets/world_model_comic.jpeg)

- [🎥 what is a world model by Fei-Fei Li video](https://youtu.be/qRG19DKT3MA?si=N84h0GBmzTMGbfJB&t=517)

>a fully consistent 3D world is required for navigation

- Here is what Fei-Fei Li thinks is required for _spatial intelligence_

![image](images/spatial_intelligence_feifeili.png)

- 🤔❓do you agree? discuss.

- [World Labs](https://www.worldlabs.ai/blog/atlas)
- [Activity 🎮 : Play around with Marble](https://marble.worldlabs.ai/)

- _NVIDIA_ using Marble world models to `augment` training of robots

- _Summary_ LLMs may struggle with spatial reasoning because they are symbolic rather than physical simulations. A text-based intelligence lacks the 'grounding' in 3D physics necessary for complex, dynamic navigation.

- _Summary_ A consistent 3D world model is essential for functional robotics because it allows the agent to hallucinate, test, and safely execute plans in a simulated mirror of reality, preventing the disastrous mistakes that an 'unplugged' conceptual AI might make when trying to manipulate the physical world.

![image](images/summary_world_model.jpeg)




## Bottleneck for robotics (~ca. 2026)

![image](images/bottlenecks_robotics.png)

- [📚YC paper club why robotics is not solved](https://www.youtube.com/watch?v=myDCd0hNqQU)



##  🤔❓What about explainability?

- is it important to have explainability for these robots?

- Link to competence and performance

- Explainability important

- But LLMs may hallucinate

- See [competence vs performance lecture](competence_vs_performace_robotics.md)

![image](images/explainability_robotics.jpeg)



## Summary

![image](images/Embodied_AI_Models_and_Challenges.png)



## Benchmarks for VLAs

- [🤗 Libero environment for spatial datasets](https://huggingface.co/docs/lerobot/en/libero)
- [OpenVLA open model for VLA](https://arxiv.org/html/2406.09246v3)

![image](https://arxiv.org/html/2406.09246v3/openvla_teaser.png)


## Open source evals for physical AI

- Run any LLM/VLA on any arm/humanoid against any real/sim benchmark.

- [https://github.com/robocurve/inspect-robots](https://github.com/robocurve/inspect-robots)


## NVIDIA tools

- [NVIDIA Omniverse™: Digital Twin and Simulation](https://www.nvidia.com/en-in/omniverse/)
- [NVIDIA IGX for edge computing](https://www.nvidia.com/en-in/edge-computing/products/igx/)
- [NVIDIA Cosmos: A frontier open platform to build, specialize, and deploy world models faster for physical AI](https://www.nvidia.com/en-in/ai/cosmos/)
- [NVIDIA Halos: full-stack safety system for physical AI](https://www.nvidia.com/en-in/ai-trust-center/halos/robotics/)

![image](https://github.com/NVIDIA/halos-outside-in-safety/blob/main/assets/architecture.png)


## Other tools

- Praxis

- a robot control model, with open weights and source code

- the following is an excerpt from 📝 [The Batch](https://www.deeplearning.ai/the-batch)

> The model takes camera images, text instructions, and the robot’s position data, predicts how the scene will change, and outputs matching robot movements. It builds on a video model fine-tuned with human-action videos and robot data, and it still needs adaptation per robot

> For developers, the weights and code are on Hugging Face and GitHub. However, the standard model needs an 80 GB GPU

## 📝 Reading 

- 📝 [The Batch](https://www.deeplearning.ai/the-batch)



## VLA Engineer roadmap

- from Learn Robotics and AI Linkedin post

1. Learn the core tools 🧠
🔹 PyTorch https://pytorch.org/
🔹 Hugging Face https://huggingface.co/
🔹 LeRobot https://lnkd.in/gRjwQCeA
🔹 Isaac Lab / Isaac Sim https://lnkd.in/dzpJQxFu https://lnkd.in/dmw6DPqt
🔹 PINK IK Solver https://lnkd.in/dcnr5EDc

2. Build simulation environments 
🧪 Create manipulation environments in Isaac Sim / Isaac Lab. 
Start with: 
🔹 myCobot 280 https://lnkd.in/dryT-hD5
🔹 SO-100 / SO-101 https://lnkd.in/dExvnGUk
Goal: 
🔹 Import robot embodiments 
🔹 Add sensors 
🔹 Create manipulation tasks 
🔹 Prepare environments for data collection 

3. Build teleoperation + data collection 
🎮 Use SO-100 / SO-101 with LeRobot and LeIsaac. 
🔹 Collect demonstrations 
🔹 Use leader-follower or VR teleoperation 
🔹 Export data into LeRobot format 
🔹 Prepare datasets for supervised fine-tuning Resources: https://lnkd.in/dX9uWqKa https://lnkd.in/giPaQCGM

4. Fine-tune VLA models 
🚀 Work with models such as: 
🔹 GR00T N1.7 https://lnkd.in/eHCdxVQp
🔹 π₀.₅ / Pi-0.5 https://lnkd.in/dcDCTezN

Learn: 
🔹 VLA input formats 
🔹 Action chunking 
🔹 Demonstration datasets 
🔹 Supervised fine-tuning 
🔹 Policy inference 
🔹 Failure modes 

5. Evaluate on benchmarks 
📊 Do not just train models. 
Evaluate them. Use: 
🔹 LIBERO https://lnkd.in/gNZPDPpe
🔹 DROID https://lnkd.in/gdbZ3vxV
🔹 RoboCasa https://robocasa.ai/
🔹 BEHAVIOR-1K https://lnkd.in/escp99mq
Measure: 
🔹 Generalization 
🔹 Task success 

The real roadmap: 
Vision → Language → Action → Data → Training → Evaluation → Deployment



## Humanoid robots India and VLA models

- [Humanoid robots India and VLA models](https://www.youtube.com/watch?v=6Y9UJTi1auE&t=1068s)







## Other applications

- healthcare

![image](https://arxiv.org/html/2505.04769v2/Healthcare.png)

- agriculture

![image](https://arxiv.org/html/2505.04769v2/agricultureVLA.png)


- disability

![image](https://arxiv.org/html/2505.04769v2/ARpdf.png)



---

## 📚 📝Curated Open-Source Teaching Resources

- [📚YC paper club why robotics is not solved](https://www.youtube.com/watch?v=myDCd0hNqQU)

| Resource / Framework | Maintainer / Institution | Key Educational Utility | Primary Focus |
| --- | --- | --- | --- |
| **LeRobot (`lerobot`)** | Hugging Face | Open-source framework providing lightweight dataset loaders, PyTorch policy implementations (ACT, Diffusion Policy, SmolVLA), and physical robot control interfaces.

 | Undergraduate practicals & physical hardware deployment. |
| **OpenVLA Ecosystem** | Stanford Vision & Learning Lab | 7B-parameter generalist manipulation model trained on the Open X-Embodiment dataset. Integrates natively with Hugging Face `transformers`.

 | Advanced undergraduate/postgraduate demonstration of end-to-end continuous action prediction.

 |
| **Open X-Embodiment** | Global Research Consortium | Standardized dataset spanning over 1 million real-world robot trajectories across 22 distinct hardware embodiments.

 | Demonstrating multi-robot cross-embodiment generalization and dataset standardization.

 |

- [The primary awesome-list repository tracking recent papers, codebases, and benchmarks combining LLMs/VLMs and robotics](https://github.com/GT-RIPL/Awesome-LLM-Robotics)
---

## 🎮 🛠️Practicals


## 🎮 🛠️Standalone Python Practical Scripts

### Script A: Conceptual Minimal VLA Model (Zero-GPU Required)

This self-contained script uses standard PyTorch components to illustrate how visual feature extraction and text embeddings concatenate to output a continuous $7\text{-DoF}$ robot trajectory vector. It runs instantly on any standard CPU.

```python
import torch
import torch.nn as nn

class ConceptualVLA(nn.Module):
    """
    Minimal conceptual VLA architecture for classroom demonstration.
    Demonstrates how vision tokens and language embeddings fuse
    to predict continuous 7-DoF robot motor commands.
    """
    def __init__(self):
        super().__init__()
        # 1. Vision Backbone: Simulates SigLIP / DINOv2 feature extraction
        self.vision_encoder = nn.Sequential(
            nn.Conv2d(in_channels=3, out_channels=32, kernel_size=5, stride=2),
            nn.ReLU(),
            nn.AdaptiveAvgPool2d((1, 1)),
            nn.Flatten()
        )
        
        # 2. Language Backbone: Simulates LLM Token Embedding layer
        self.text_embedding = nn.Embedding(num_embeddings=200, embedding_dim=32)
        
        # 3. Action Head: Predicts 7-DoF (dx, dy, dz, droll, dpitch, dyaw, gripper)
        self.action_head = nn.Sequential(
            nn.Linear(32 + 32, 64),
            nn.ReLU(),
            nn.Linear(64, 7)
        )

    def forward(self, image_tensor, text_tokens):
        # Extract features from both input modalities
        visual_feats = self.vision_encoder(image_tensor)
        text_feats = self.text_embedding(text_tokens).mean(dim=1)
        
        # Multimodal fusion via feature concatenation
        fused_context = torch.cat([visual_feats, text_feats], dim=-1)
        
        # Output continuous 7-DoF motor control vector
        action_vector = self.action_head(fused_context)
        return action_vector

if __name__ == "__main__":
    # Instantiate toy model
    vla = ConceptualVLA()
    
    # 1. Simulate RGB Camera Frame (Batch=1, Channels=3, Height=224, Width=224)
    simulated_camera_frame = torch.randn(1, 3, 224, 224)
    
    # 2. Simulate Tokenized Instruction: "Pick up the red block"
    simulated_prompt_tokens = torch.tensor([[12, 45, 89, 102]])
    
    # 3. Forward pass
    predicted_action = vla(simulated_camera_frame, simulated_prompt_tokens)
    
    labels = ["dx (m)", "dy (m)", "dz (m)", "droll (rad)", "dpitch (rad)", "dyaw (rad)", "gripper (0-1)"]
    values = predicted_action.detach().numpy()[0]
    
    print("=" * 50)
    print("  SIMULATED VLA PREDICTED 7-DoF ACTION OUTPUT")
    print("=" * 50)
    for label, val in zip(labels, values):
        print(f"  {label:<15}: {val:+.4f}")
    print("=" * 50)

```

---

### Script B: Quantized Real OpenVLA 7B Inference (4-bit via `bitsandbytes`)

Standard OpenVLA in 16-bit precision requires over $16\text{ GB}$ of VRAM. Applying 4-bit quantization via `bitsandbytes` reduces the VRAM requirement down to approximately $5\text{ GB}$ to $7\text{ GB}$, making real inference accessible on consumer GPUs or Google Colab T4 runtimes.

```python
import torch
from PIL import Image
import requests
from transformers import AutoModelForVision2Seq, AutoProcessor, BitsAndBytesConfig

# 1. Configure 4-bit quantization to fit within limited GPU VRAM
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.bfloat16
)

print("Loading OpenVLA-7B model and processor...")

# 2. Load OpenVLA Processor and Quantized Weights
processor = AutoProcessor.from_pretrained("openvla/openvla-7b", trust_remote_code=True)
vla_model = AutoModelForVision2Seq.from_pretrained(
    "openvla/openvla-7b",
    quantization_config=quantization_config,
    low_cpu_mem_usage=True,
    trust_remote_code=True
)

# 3. Download sample tabletop camera frame
img_url = "https://raw.githubusercontent.com/openvla/openvla/main/assets/bridge_example.png"
image = Image.open(requests.get(img_url, stream=True).raw).convert("RGB")

# 4. Formulate task instruction
prompt = "In: What action should the robot take to pick up the cucumber? \nOut:"

# 5. Predict action vector
inputs = processor(prompt, image).to("cuda")
predicted_action = vla_model.predict_action(**inputs, unnorm_key="bridge_orig", do_sample=False)

print("\n" + "=" * 50)
print("  OPENVLA REAL-WORLD PREDICTED ACTION VECTOR")
print("=" * 50)
print("Action Vector [x, y, z, roll, pitch, yaw, gripper]:")
print(predicted_action)
print("=" * 50)

```

---

## 4. Google Colab Notebook Structure (`.ipynb` Ready)

Below is the cell-by-cell Markdown structure for setting up a complete Google Colab practical session for students.

# 🤖 Lab Session: Introduction to Vision-Language-Action (VLA) Models

**Module:** Autonomous Mobile Robotics & VLA Architectures

**Runtime Requirements:**

* **Part 1:** CPU or GPU (Instant Execution)
* **Part 2:** T4 GPU (`Runtime` -> `Change runtime type` -> `T4 GPU`)

---

## Setup Dependenciesbash


```python
!pip install -q torch torchvision transformers accelerate bitsandbytes pillow timm

```

---

## Part 1: Conceptual VLA Architecture (Zero-GPU / Instant Execution)

This section demonstrates the internal components of a VLA:
1. Processing a camera image through a **Vision Encoder**.
2. Processing a text prompt through a **Language Encoder**.
3. Fusing representations to predict continuous **7-DoF motor actions** $(dx, dy, dz, d\text{roll}, d\text{pitch}, d\text{yaw}, \text{gripper})$.

```python
import torch
import torch.nn as nn

class MinimalVLA(nn.Module):
    def __init__(self):
        super().__init__()
        self.vision_backbone = nn.Sequential(
            nn.Conv2d(3, 32, kernel_size=5, stride=2),
            nn.ReLU(),
            nn.AdaptiveAvgPool2d((1, 1)),
            nn.Flatten()
        )
        self.text_embedding = nn.Embedding(200, 32)
        self.action_head = nn.Sequential(
            nn.Linear(32 + 32, 64),
            nn.ReLU(),
            nn.Linear(64, 7)
        )

    def forward(self, image_tensor, text_tokens):
        visual_feats = self.vision_backbone(image_tensor)
        text_feats = self.text_embedding(text_tokens).mean(dim=1)
        fused_context = torch.cat([visual_feats, text_feats], dim=-1)
        return self.action_head(fused_context)

# Execution
model = MinimalVLA()
simulated_image = torch.randn(1, 3, 224, 224)
simulated_tokens = torch.tensor([[12, 45, 89, 102]])

predicted_actions = model(simulated_image, simulated_tokens)
labels = ["dx (m)", "dy (m)", "dz (m)", "droll (rad)", "dpitch (rad)", "dyaw (rad)", "gripper (0-1)"]

print("=" * 50)
print("  CONCEPTUAL VLA 7-DoF PREDICTION OUTPUT")
print("=" * 50)
for label, val in zip(labels, predicted_actions.detach().numpy()[0]):
    print(f"  {label:<15}: {val:+.4f}")
print("=" * 50)

```

---

## Part 2: Real-World OpenVLA 7B Inference (Requires T4 GPU)

This section loads OpenVLA-7B using **4-bit quantization (`bitsandbytes`)**. 4-bit quantization reduces GPU memory usage from $16\text{ GB}$ down to $\sim 5\text{ GB}$, fitting within the free Google Colab T4 GPU quota.

```python
import torch
from PIL import Image
import requests
from transformers import AutoModelForVision2Seq, AutoProcessor, BitsAndBytesConfig

# 1. Configure 4-Bit Quantization
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.bfloat16
)

print("Loading OpenVLA-7B processor and quantized model...")

# 2. Load Model & Processor
processor = AutoProcessor.from_pretrained("openvla/openvla-7b", trust_remote_code=True)
vla_model = AutoModelForVision2Seq.from_pretrained(
    "openvla/openvla-7b",
    quantization_config=quantization_config,
    low_cpu_mem_usage=True,
    trust_remote_code=True
)

# 3. Download Test Image
img_url = "[https://raw.githubusercontent.com/openvla/openvla/main/assets/bridge_example.png](https://raw.githubusercontent.com/openvla/openvla/main/assets/bridge_example.png)"
image = Image.open(requests.get(img_url, stream=True).raw).convert("RGB")

# 4. Define Prompt
prompt = "In: What action should the robot take to pick up the cucumber? \nOut:"

# 5. Predict Action Vector
inputs = processor(prompt, image).to("cuda")
predicted_action = vla_model.predict_action(**inputs, unnorm_key="bridge_orig", do_sample=False)

print("\n" + "=" * 50)
print("  OPENVLA PREDICTED 7-DoF ACTION VECTOR")
print("=" * 50)
print(predicted_action)
print("=" * 50)

```

```

```
