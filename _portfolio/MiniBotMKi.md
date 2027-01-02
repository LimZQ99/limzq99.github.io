---
title: "MiniBotMK1"
excerpt: "I designed a compact mobile robot for voice-guided navigation, fitting a LiDAR sensor, onboard computer and two-wheel drive around a 195 × 159 mm base."
layout: single
author_profile: true
header:
  teaser: /assets/images/projects/minibot/isoview.png

chassis_gallery:
  - url: /assets/images/projects/minibot/innerview.png
    image_path: /assets/images/projects/minibot/innerview.png
    alt: "Open chassis with the LiDAR on a raised bracket in front of the green computer board"
    title: "Internal layout with the top cover removed"
  - url: /assets/images/projects/minibot/bottomview.png
    image_path: /assets/images/projects/minibot/bottomview.png
    alt: "Underside of the open frame with two treaded side wheels and two rear castors"
    title: "Drive wheels and rear castors"
---

## Project Overview

I designed MiniBotMK1 to navigate between rooms on spoken commands. Once the operator names a room, the robot has to find its own way there without hitting a wall or obstacle.

The LiDAR needed a clear view over the enclosure, but the 141 mm height limit included the sensor and its mount. That constraint shaped the layout of the chassis.

| Parameter | Description |
|---|---|
| Design brief | FIRA Aibot Voice Command Challenge Standard Platform |
| Base frame | 195 × 159 mm, excluding the wheels |
| Competition size limit | 281 × 306 × 141 mm (L × W × H) |
| Drive layout | Two independently driven wheels and two rear castors |


{% include figure image_path="/assets/images/projects/minibot/isoview.png" popup=true alt="MiniBotMK1 CAD assembly with a white enclosure, treaded side wheels and a black LiDAR above the front of the cover" caption="The LiDAR projects through the top cover, leaving the rest of the electronics inside the chassis." %}

## Mechanical Design

### Wheel Layout

I placed the two drive wheels on opposite sides of the frame, ahead of the rear castors. The robot can steer by varying the speed of each wheel. Driving the wheels in opposite directions lets it turn in place, which is useful when lining up with a doorway.

### Fitting the LiDAR and Computer

I recessed the LiDAR body into the chassis so that only the scanning head sits above the cover. A separate bracket holds the sensor in place when I remove the top panel.

The onboard computer sits directly behind the LiDAR, between the wheels. The removable panel gives access to the board and its connectors from above.

{% include gallery id="chassis_gallery" caption="With the cover off, the LiDAR bracket and computer are visible from above. The underside view shows how the two castors fit beneath the rear compartment." %}


## Voice Navigation Requirements

The challenge requires ROS, LiDAR and simultaneous localisation and mapping (SLAM). The operator can request the three rooms in any order, so the robot needs to plan each route from its current position.

The robot must stop at each marked point for at least three seconds. After the third room, it must ask for the next instruction over its speaker. A final voice command sends it back to the start, where it must pause for at least three seconds before announcing that the mission is complete.


<!-- ## Prototype and Testing -->

<!-- Add a photo or video and one test run. Which rooms did it reach, how accurately did it stop, and did it return to the start? -->

<!-- ## Final Results -->
<!-- 
Add the trial time, score or placing if applicable. -->

<!-- ## Lessons Learned -->

<!-- Describe one issue you encountered during testing, what you changed and how it affected the next run.
{% endcomment %} -->
