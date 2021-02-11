# Introduction
This repo hosts two simulated environments for AE5117's course project. The environments are built under the [OpenAI Gym](https://github.com/openai/gym)'s framework. Both consider kinematics only (no Newton's Second Law). Current environments were tested under **Ubuntu 18.04** and **macOS Mojave**, but other recent flavors of Linux, MacOS should be no problem running them. 

Students and interested people can test their control algorithms using these environments. Students are encouraged to develop their own features on top of these. If having problems, open an issue. UC Students can also post their questions or issues on Canvas.
 
1. **TriPuller** environment: control the catcher approaching the randomly placed target (stationary). 3 controllable agents available with each tethered with the catcher. Agents are placed on the corners of a equilateral triangle. Each agent has two options of action: `pull the cable` or `do nothing`.
2. **TwoCarrier** environment: control the carriers transporting a slender rod from inside of a room to the outside. 2 controllable agents available and are rigidly attached to the rod. The room is in rectangular shaped with only one exit located on the north. Each agent has four options of action: `move up`, `move down`, `move left` and `move right`. 
