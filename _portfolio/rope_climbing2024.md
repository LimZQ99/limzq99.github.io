---
title: "U-Rock 2024 - Rope Climbing"
excerpt: "Mechanical and electrical design and development of the rope climbing robot"
layout: single
author_profile: true
header:
  teaser: /assets/images/projects/rope2024/isoview.png

cad_gallery:
  - url: /assets/images/projects/rope2024/isoview.png
    image_path: /assets/images/projects/rope2024/isoview.png
    alt: "CAD model of the rope-climbing robot in its folded position"
    title: "Isometric View"

  - url: /assets/images/projects/rope2024/Electronics.png
    image_path: /assets/images/projects/rope2024/Electronics.png
    alt: "Raspberry Pi and wiring mounted inside the robot"
    title: "Electronics"
---

## Project Overview

I worked with the UTAR Robotic Society to build a rope-climbing robot for U-Rock 2024. The challenge was to climb a rope set at 120 degrees, move onto a horizontal section and drop a dart onto a target without human assistance.

The robot used two grippers, a motor-driven folding body and a dart release mechanism. A Raspberry Pi 5 controlled the robot.

## Project Information

| Parameter | Description |
|---|---|
| Year | 2024 |
| Organisation | UTAR Robotic Society |
| Role | Mechanical and Electrical Design |
| Robot | Rope Climbing Robot |
| Technologies | Custom gripper |
| Category | Robotics and Mechatronics |
| Competition Category | U-Rock 2024 - Rope Climbing |


## Design Objectives

- Build a prototype that could complete the course and release the dart.
- Design grippers that could support the robot throughout the climb.
- Build a compact controller for the actuators.
- Keep the robot within a 300 mm × 300 mm footprint and a 3 kg weight limit.

## My Contributions

As part of the development team, I was responsible for the mechanical and electrical development of the robot.

### Mechanical Development

- Designed the robot to fit within the size and weight limits.
- Designed grippers to hold the rope and pull the robot up the incline.

### Electrical Development

- Designed a Raspberry Pi 5 controller to drive the motors and read the sensors.
- Designed the robot's power system.
- Performed cable routing, wiring and electrical component installation.
- Conducted power system testing and verification.

## Mechanical Design

### Overall Mechanical Assembly

{% include gallery id="cad_gallery" caption="The folded robot in CAD and the electronics inside the prototype." %}

The mechanical assembly was designed with consideration
of structural rigidity, compactness, component
accessibility and ease of assembly.

The design had to accommodate the size limit, electronics and sensors while keeping overall weight light.

![Overall Mechanical Assembly](/assets/images/projects/rope2024/isoview.png)

*Figure 1: CAD model of the robot mechanical assembly.*

### Internal Component Arrangement

![CAD model of the fully extended rope-climbing robot](/assets/images/projects/rope2024/full_CAD.png)

*Figure 2: The robot fully extended.*


### Custom Gripper

We designed a custom gripper that is simple and reliable.


![Gripper CAD](/assets/images/projects/rope2024/gripper.png)

*Figure 3: Isometric view of the gripper.*

![Gripper-Open CAD](/assets/images/projects/rope2024/grip_open.png)

*Figure 4: The gripper in its open position.*

![Assembled red gripper with its servo mounted in the frame](/assets/images/projects/rope2024/act_gripper.png)

*Figure 5: The assembled gripper.*


## Electrical Design

### Electrical Component Integration

![Raspberry Pi and power distribution wiring on the prototype](/assets/images/projects/rope2024/Electronics.png)

*Figure 6: Electronics installed on the prototype.*



## Engineering Challenges

### Reaching the Horizontal Rope

This was our team's first rope-climbing robot. During testing, we found that the robot was too short to make the transition. While the rear gripper held the inclined rope, the front gripper could not reach far enough along the horizontal section.

The robot climbed the incline within the time limit. We ran out of time to extend the body for the 2024 competition, so we used what we learned to design [longer folding arms for the 2025 robot]({{ '/portfolio/rope2025/' | relative_url }}).

## Final Results

### Completed Prototype

![Completed Rope Climbing Robot](/assets/images/projects/rope2024/full.png)

*Figure 7: The 2024 prototype on the inclined rope.*


## Lessons Learned

### Technical Development

- Improved my understanding of mechanical design and structural optimisation.
- Strengthened my CAD modelling and mechanical assembly skills.
- Gained experience in iterative prototyping, fabrication and mechanical troubleshooting.
- Developed a better understanding of design for manufacturing and assembly.
- Strengthened my knowledge of electrical power system design and component integration.
- Developed a better understanding of the interaction between mechanical, electrical and software systems.

### Professional Development

- Strengthened engineering problem-solving and decision-making skills.
- Developed better time, budget and resource management skills.
- Developed a better understanding of engineering trade-offs involving cost, development time
  and system reliability.

### Future Improvements

- Increase the length of the robot.
- Reduce the weight of the robot further.
