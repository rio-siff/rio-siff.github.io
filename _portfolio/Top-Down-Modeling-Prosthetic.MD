---
title: "Top-Down Modeling Prosthetic"
excerpt: "An ultrasound probe holder device for ER nurse Ellie."
header:
  image: /assets/img/Slim_Probe_Cast.JPG
  teaser: /assets/img/Slim_Probe_Cast.JPG
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
---

## Ellie's Need
Ellie is an emergency room (ER) nurse at Vanderbilt Medical Center. She only has one hand and reached out to our class to see if we could make a gadget that would help her hold an ultrasound probe. She does not use a prosthetic and can do most things completely fine with one hand. In the ER, they sometimes use an ultrasound probe to find a patient’s veins and start an IV. She needs to use one hand to start an IV, and the other hand to hold the ultrasound probe and find the vein. She used tape to secure the ultrasound probe to her nub, but the tap fell off and looked unprofessional. For this reason, she asked for a gadget to help her hold the ultrasound probe. 

## Hybrid Modeling
I used hybrid modeling to design my ultrasound probe holder. It was extremely helpful to build parts of the device directly off the imported hand and probe components. First, I positioned the probe holder close to Ellie’s palm. I built an upper hand brace that contours to the top of Ellie’s nub. I then built a probe holder that fits the probe. I made a dovetail latch on the upper hand brace component. Then, I switched to the probe holder component. I projected the dovetail latch from the upper hand brace and made an offset dovetail joint that could fit into the dovetail latch with clearance. Using extrude and join bodies, I joined the dovetail joint to the probe holder. I repeated this process for the large probe, which was done in a separate hybrid assembly. Being able to see the two parts next to each other and work on them in the same assembly made for a faster and more accurate process than if I had to make the two interlocking components in separate files. 

## Design and Testing
Many factors went into choosing my design. I thought that having two different probe holders would best allow for a tight fit that securely held the slim probe and large probe. As Ellie had good wrist mobility, I chose to make the hand brace small and put it on top of her nub so that she still had full range of motion in her wrist. I chose a dovetail joint because it was simple to slide in and securely held the upper hand brace and probe holder together. I chose a Velcro strap to attach the upper hand brace to her wrist as it could be precisely tightened for a perfect fit. 

Testing the device with Ellie was very helpful. Ellie did not like my design, and she said it felt awkward. She rotated it around 180 degrees vertically so that the hand brace was under her palm and shared that she preferred that version. 

![Testing with Ellie](/assets/img/Ellie_Top.JPG) ![Testing with Ellie](/assets/img/Ellie_Bottom.JPG)

## Limitations
Based on Ellie’s feedback, if I were to continue the project, I would change the location of the hand brace to be below her palm. If I had more time, I would add degrees of freedom to the device so that Ellie could rotate the probe. Ideally, the probe holder would be able to rotate but then lock into position to maintain stability. In addition, I would like to explore universal solutions that could hold a variety of different sized probes. 

## Material Choice
I used Formlabs Clear Resin V5 for the upper hand brace and PLA for the slim and large probe holders. I chose these materials due to their ready availability in the Digital Fabrication Lab and because they were safe for the brief skin contact on testing day. However, for regular use in an emergency room, I would print the upper hand brace with Formlabs Tough 1500 Resin, which is certified biocompatible for extended skin contact and would hold up well to frequent wiping. I would also print the slim and large probe holders with PETG, which also holds up well to frequent wiping and is more gentle on the ultrasound probes than PLA. 

![Device](/assets/img/Device_for_Ellie.JPG)

![Slim Probe Holder](/assets/img/Slim_Probe_Cast.JPG)

![Large Probe Holder](/assets/img/Large_Probe_Cast.JPG)

## CAD Model
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf5a43841c2b45e489?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfa6748489e9042e8d?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

