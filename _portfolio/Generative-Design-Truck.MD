---
title: "Generative Design Skateboard Truck"
excerpt: "Skateboard truck hanger created with generative design and powder printed"
header:
  image: /assets/img/Truck_Hanger_Skateboard.JPG
  teaser: /assets/img/Truck_Hanger_Skateboard.JPG
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
---

In generative design, a computer mathematically calculates and generates a part to minimize mass or maximize stiffness. The designer must define preserved geometry, obstacle geometry, and load cases. All three influence the part design. Preserved geometries are the areas the computer must include in the final part. Obstacle geometries are the areas that are off limits for the build. The applied load cases are the forces the part may experience and must be strong enough to withstand. Generative design creates organic shapes with holes that minimize mass but have more complexity. Powder bed fusion allows manufacturers to produce these designs when more traditional manufacturing methods cannot. Powder bed fusion uses a laser to melt small plastic or metal particles. These small particles fuse together and form one layer of the part. Layer by layer, the part is built. Generative design and powder printing have many applications in the automotive industry, where these technologies can be used to design lighter parts. For example, electric vehicle maker [Arcimoto](https://www.metal-am.com/significant-weight-savings-in-arcimoto-electric-vehicle-through-metal-additive-manufacturing/) used generative design to create a steel steering knuckle that was 36% lighter than the previous design. In addition, the previous component involved welding nine parts together, and this new part can be made as a single part using metal powder printing. 

It is important for the applied loads to be as realistic as possible. If the applied load cases are not accurate, then the model could fail when it is exposed to new, different forces in the real world. To determine the forces to apply to the model, I considered the different forces the skateboard hanger encounters as someone rides it. When the skateboard is in motion, the skateboard hanger is experiencing the downward forces of the rider’s weight and the motor’s weight. When the rider turns left and right, the skateboard hanger experiences a force. When they accelerate and brake, the hanger also experiences forces. The motor generates a torque as it spins, and the motor mounting plate experiences an equal and opposite counter torque. The forces I applied, their magnitude, location, and reasoning are listed in more detail in the forces table. 

AlSi10Mg aluminum and 17-4 PH stainless steel are commonly used materials in metal powder printing. AlSi10Mg aluminum is lightweight but strong, while 17-4 PH stainless steel offers significantly higher strength and stiffness, but with a higher density. Surprisingly, despite having a higher density, the 17-4 PH stainless steel generative design outcome looked identical to the AlSi10Mg aluminum outcome. Both models had the same structure, and the various lines and shapes on each hanger appeared to have the same thickness. The AlSi10Mg aluminum skateboard hanger had a volume of 51,234 mm^3, while the 17-4 PH stainless steel skateboard hanger had a volume of 51,277 mm^3. The 17-4 PH stainless steel skateboard hanger was more than twice the mass of the AlSi10Mg aluminum skateboard hanger, with a mass of 0.4 kg compared to a mass of 0.137 kg, respectively. 

Generative design is extremely useful because it lets designers and manufacturers produce parts that minimize mass, maximize stiffness, or fall somewhere in between. It also allows for a design that consists of one component instead of requiring multiple separate components. However, there are some drawbacks. Generative design relies on the applied load cases to build a model that can withstand those forces. If the applied load cases are not accurate, the model could fail. There may be forces the designers and engineers did not anticipate that would place stress on the model and cause it to fail. Additionally, engineers may have anticipated a force, but the magnitude and direction of the force they applied in the load case is not representative of the magnitude and direction of the force in the real world. A failing part reduces the lifespan of a machine, impacts the production quality of the machine, and can have disastrous safety consequences.  

Another drawback of generative design is that it does not consider aerodynamics. When running a generative design study in Fusion, the options given are to minimize mass or maximize stiffness. There is no option to maximize aerodynamic design. There are certain parts that prioritize an aerodynamic design over minimizing mass. For example, while an airplane wing wants to minimize mass to save on fuel costs, above all, the wing must be aerodynamic so the plane can fly. The organic shapes and holes created by generative design may minimize mass, but they do not consider the outline needed to direct airflow and generate lift. 

Finally, many generative design studies produce parts that cannot be manufactured by traditional means such as injection molding and need to be produced by powder printing. Powder printing has several drawbacks that may lead manufacturers to choose more traditional design and machining methods. Powder printing is more expensive and takes longer to produce parts than injection molding. Powder prints also experience shrinkage. 

For these reasons, I believe that parts requiring a high level of safety, parts that will likely be exposed to various, large forces difficult to estimate, and parts requiring a highly aerodynamic design are not the best candidates for generative design. Generative design would be most useful in applications where minimizing mass is critical, and the part is not exposed to many large forces that are difficult to estimate. Generative design would be useful in the aerospace and automotive industries to help make cars, planes, and space shuttles lighter. For example, using generative design to redesign seatbelts and chairs on airplanes to make the overall plane lighter. 

## CAD Model - Aluminum AlSi10Mg 
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf5fbcd3f6c0263dcc?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

## CAD Model - Stainless Steel 17-4 PH
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf35907b5b09677fdb?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

## Photos
![Truck Hanger Front](/assets/img/Render_Skate.PNG)
![Truck Hanger Front](/assets/img/Truck_Hanger_Front.JPG)
![Truck Hanger Back](/assets/img/Truck_Hanger_Back.JPG)
![Truck hanger attached to skateboard](/assets/img/Truck_Hanger_Skateboard.JPG)
![Truck hanger attached to skateboard with wheels on](/assets/img/Skateboard_with_Wheels.JPG)
![Wheels turning](/assets/img/Turning.gif)
![Motor rotating](/assets/img/Motor_Rotating.gif)

## Forces Table
## Forces Table

| Force | Magnitude | Location Where the Force was Applied | Reasoning |
| --- | --- | --- | --- |
| Rider Weight | 1000 N | Axle ends | I tested every load case with a weight representative of a large rider to ensure the skateboard could support a heavy person. |
| Vertical Impact | 2000 N | Axle ends | I doubled the weight of my large rider to represent the impact felt when landing a jump or hitting a dent. |
| Right Turn | 400 N | Axle ends | When the skateboard turns right, the skateboard hanger experiences a force pushing to the right. |
| Left Turn | 400 N | Axle ends | When the skateboard turns left, the skateboard hanger experiences a force pushing to the left. |
| Acceleration | 400 N | Driven axle | When the motor accelerates, the ground pushes up against the wheels to spin them faster. The driven axle also experiences this upward force. |
| Braking | 400 N | Driven axle | When the motor decelerates, the wheels push down against the ground to slow down. The driven axle also experiences this downward force. |
| Motor Torque | 8 Nm | Motor mounting plate | The motor generates torque as it spins. In response, the motor mounting plate experiences an equal and opposite counter torque. The Flipsky 6374 motor on the skateboard can generate 8 Nm of torque. |
| Motor Weight | 10 N | Remote force set at the CoG of the motor, and applied to the motor mounting plate | The motor mounting plate must support the attached motor in all load cases. The Flipsky motor weighs about 10 N. |


