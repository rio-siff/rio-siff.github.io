---
title: "Microfluidic Device"
excerpt: "Multi-material needle nose pliers capable of picking up resistors."
header:
  image: /assets/img/uFluidic_Cast.JPG
  teaser: /assets/img/uFluidic_Cast.JPG
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
---

## Introduction
Pinch flow fractionation is a way to separate particles based on size by laminar fluid flow. Particles in a liquid solution enter a narrow channel called the pinch section and are pushed up against the wall by a fast moving buffer solution. When the particles exit the narrow pinch section into a much wider section called the broad section, they spread out into the wider area based on their size. The location of each particle can be calculated given the diameter of the particle, the width of the pinch section, and the width of the broad section. This technique allows for particles to be separated based on the geometry of the channels they pass through, without any filters or other sorting methods.  

Enhanced pinch flow further separates particles by adding a snake segment after the pinch section. The snake segment starts with a narrow enhancing segment and then widens into a wide enhancing segment to apply the principles of pinch flow fractionation and further separate the particles. The location of the particle can be calculated given the resistance of the enhancing segment, the resistance of the sink segment, the width of the pinch section, the radius of the particle, and the width of the wide enhancing segment.  

Pinched flow fractionation would be useful for separating cancer cells from white blood cells in the blood. As cells are sensitive, pinched flow fractionation separates the particles more gently than filtration or using a centrifuge. Filters can get clogged quickly, which disrupts flow rates. However, pinched flow fractionation separates the cells without touching them. ([Source](https://pubs.rsc.org/lc/article/15/24/4598/481492/Separation-of-cancer-cells-from-white-blood-cells))

## Design
I wanted to make the pinch section as small as possible to give my particles the greatest amount of separation. However, the pinch width to height of channel ratio had to be at least 2:1. Since my particles ranged in size from 53 – 63 um for the small particles and 125 – 150 um for the large particles, I made the height of the channel 0.3 mm to ensure no particles became stuck. For a 2:1 ratio, I made the pinch section width 0.6 mm. 
![CAD Sketch](/assets/img/uFluidic_Device_Sketch.png)

I had my snake segment start 8 mm away from the pinch section to give my particles time to reach their calculated heights. I made the width of the narrow enhancing segment 3.5 mm. This was narrow so that the particles could still experience separation from the snake segment, but also larger enough that particles that had not fully reached their calculated height would still enter the snake segment. I made the sink segment 9.5 mm wide to ensure that the buffer did not face a path of high resistance. The snake channel wall was a width of 1.5 mm to ensure proper bonding. This left the width of the enhancing segment to be 8 mm. I left 3 mm between the end of the snake and the start of the collecting outlet guide walls to not upset the flow resistance. My narrow segment was 26 mm long to optimize particle separation. The 8mm length of the wide enhancing region and 3 mm before the start of the collection outlet guide walls was space for the particles to reach their calculated height 

After the snake segment, the calculated distance between the average large particle and average small particle was 1.818 mm. Therefore, I put the outlet guide wall between the small and large particle outlets 0.909 mm below the expected vertical location of the small particle. I wanted to use as much of the slide as possible, so I put the centers of the outlet hole circles 1mm from the bonding zone.  

## Instructions
Decide on the design, size, and placements of your channels to optimize particle separation. Print a resin mold for casting PDMS. After printing the resin mold, wash the device for 5 minutes on the print bed, then 5 minutes off the print bed. Let the device dry for at least 30 minutes, leaning it upside down and taking care to not touch the channels. Cure the mold for 60 seconds with supports on. Finally, remove any support material. 
![Mold](/assets/img/uFluidic_Mold.JPG)
![Cast](/assets/img/uFluidic_Cast.JPG)
![Plasma](/assets/img/Plasma-Treating-Image.jpg)

## Discussion
Resin printing is used compared to other manufacturing techniques because of the high resolution offered by resin printing. Resin printing offers a minimum Z resolution of 25 um, which allows for exact channel height, and a minimum feature size of 50 um, which allows for precise channel placement. In addition, resin molds are compatible with PDMS casting. 

To handle a wider range of particle sizes, I can increase separation with a larger mold for a larger glass slide. I could decrease the pinch segment width and lengthen the narrow enhancing segment. Based on testing, I can also have the outlet guide rails start earlier than 3mm from the end of the snake wall, for example, 1 mm from the snake wall, to ensure the particles enter the correct outlets. I could also add a third snake segment and more outlet holes for the wider range of particles. 

The particles cannot have a diameter greater than the pinch section width or be greater than the channel height. For the lower limit, they cannot be so small that they are attracted by electrostatic forces to each other or the wall, which would change the position of the particles.

## Demonstration Video

[![UFluidic Testing](https://img.youtube.com/vi/yY1GPqDhDdI/0.jpg)](https://youtu.be/yY1GPqDhDdI)

Click the image above to watch the video.

![Testing 1](/assets/img/Testing_1.JPG)
![Testing 2](/assets/img/Testing_2.JPG)
