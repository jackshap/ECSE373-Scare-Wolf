# ScareWolf

<!-- Title: name of your project -->

## Team Members and Roles
> *Describe the roles and responsibilities of each member of your team. For example: Did they help with the implementation of a certain component of the project? Did they analyze or run experiments on the implementation to gather results or data? Did they help plot the data and write up the project description?*

| Team Member | Role | Responsibilities |
| :--- | :--- | :--- |
| Alvin Liu | Field Generation and Scene Setup | In charge of field generation and scene setup. He was responsible for the randomly generated trees, ensuring that they were spaced out, and coding the kill animation for the spheres upon contact with our robot. |
| Kyle Lim | Cameras and Computer Vision | Designed, calibrated, and implemented the cameras and computer vision. Using the color values provided by Alvin, he was able to calibrate the camera to locate trees and the spheres. Additionally, he created the swivel camera which was used to locate and track the sphere in closer ranges. |
| Jack Shapiro | Robot Design | New robot design. He took the existing KUKA YouBot model from CoppeliaSim, stripped it down to only the components we needed so as to make sure the weight of unnecessary items wasn’t holding us back and coded the new kinematics of the holonomic robot. |
| Anselm Kabwa | Path Planning | Path Planning design for the robot and the wolf/sphere. His role also involved many levels of testing since the speed and efficiency of the robot reaching the wolf is key to our project. |

Once we had a final project, we each tested the system and recorded data on different parameter changes in order to ensure that we had maximized our system. All members also helped with the write up and plotting of data for the github.

## Introduction

> *What is the motivation for choosing this problem? What ECSE 373 robotics concepts are you using to solve this problem? Summarize the final deliverable (i.e. what you will eventually demo).*

Livestock deaths are a continuous problem for farmers, and our team wanted to design a robot to address the issue. With our robot design, the ScareWolf, rather than having to constantly monitor the livestock, a mobile robot would patrol around the fenceline, track a predator, and chase it down once it is identified. The design will utilize potential fields and A* concepts for pathplanning, proportional control for mobility, and computer vision to map out and identify the environment. The final deliverable will be a scene with a pen in the middle with a randomly generated environment with simulated trees to serve as obstacles, and a predator modeled as a blue sphere that makes its way to the middle pen. The designed robot will identify the danger and make its way over to intercept the predator before it reaches the fenceline. The intended goal is for the robot to reach the predator model before the predator reaches the middle pen 100% of the time.

### Motivation

### ECSE 373 Concepts Used

### Final Deliverable

## Approach

> *What are the main "building blocks" of your system? How did you implement each of them? Why did you choose to implement them this way? How did the ECSE 373 concepts you learned inform your approach to each part? What experiments did you conduct and what data did you gather to measure the performance of the system or define success?*

### Building Blocks

#### Building Block 1

#### Building Block 2

#### Building Block 3

#### Building Block 4

### Experiments and Metrics of Success

### System Flow Chart

> *Include a summary flow chart of how different components in your implementation interface with each other.*

<!-- ![Flow chart](images/flowchart.png) -->

### Messages and Data Passed Between Components

| From | To | Message / Data |
| :--- | :--- | :--- |
|  |  |  |
|  |  |  |

### Required Plugins and Python Packages

> *List the additional plugins and Python packages required to run the simulation files on CoppeliaSim and Python.*

| Plugin / Package | Version | Purpose |
| :--- | :--- | :--- |
| CoppeliaSim |  |  |
|  |  |  |

### Running the Simulation

## Results

> *Include images of your final implementation and GIFs of some part of your system in action. Embed videos of your working implementation by first uploading them to YouTube. Go over any quantitative data as a table or graphical plot, talk about the performance qualitatively, and discuss whether the implementation met the team's pre-determined metrics of success. If it did, why was it successful? If it did not, what could have been done instead?*

### Final Implementation

<!-- ![Final implementation](images/final_scene.png) -->

### System in Action

<!-- ![Demo GIF](images/demo.gif) -->

### Video Demo

<!-- [![Video demo](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID) -->

### Quantitative Results

We measured the success of the ScareWolf design by running the full system over four separate trials of 100 simulated wolves each. The process was replicated using a new field generation as well as a new iteration of trees counting between 40 and 60 as well as having the wolf spawn at random points along the edge of the environment. The speed of the wolf was 0.2 m/s and the speed of the robot was 0.3 m/s. A successful trial was considered when the robot reached the wolf before the wolf reached the fence in the middle of the pen. The overall success rate after each iteration was 75%. We saw that across the trials the higher number of trees is associated with a drop in success rate although qualitatively we also saw that a method of catching the wolves is having them get stuck behind obstacles.

#### Wolf Speed 0.2 m/s, Robot Speed 0.3 m/s

| Attempt | Wolves Intercepted | Success Rate | Number of Trees |
| :-: | :-: | :-: | :-: |
| 1 | 69/100 | 69% | 50 |
| 2 | 75/100 | 75% | 42 |
| 3 | 75/100 | 75% | 45 |
| 4 | 81/100 | 81% | 41 |
| **Average** | **75/100** | **75%** | **44.5** |

We then tested increasing the wolf velocity to 0.25 m/s to see how much that affects the amount of wolves intercepted. This data shows how much the speed of the wolf affects our success rate with a drop of success rate of 18.5%. Even in an environment with less average trees the success rate drop is still this much. For us this means when designing an intercepting robot it is important to have a robot that is quicker than the wolf by 50% or more. Else the amount of wolves intercepted goes down a lot with every decrease in speed differential.

#### Wolf Speed 0.25 m/s, Robot Speed 0.3 m/s

| Attempt | Wolves Intercepted | Success Rate | Number of Trees |
| :-: | :-: | :-: | :-: |
| 1 | 53/100 | 53% | 41 |
| 2 | 60/100 | 60% | 42 |
| **Average** | **56.5/100** | **56.5%** | **41.5** |

<!-- ![Plot](images/plot.png) -->

### Qualitative Performance

### Did We Meet Our Metrics of Success?

## Conclusion

> *Summarize what you did and the result that you achieved. Discuss how the work can be further developed or improved in the future.*

### Summary

### Future Work
