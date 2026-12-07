---
layout: project
title: Pedestrian Bridge Design
description: Statics Analysis and Design of Lightweight Pedestrian and Small Vehicle Bridge Across Ithaca Gorge

featured: false   # change to true to always show this project on your home page
image: /assets/images/bridge-cover.jpg
imagealt: Line-art CAD drawing of a vintage lightweight pedestrian bridge
---

For ENGRD 2020 Statics, we were asked to design and analysis a truss design for a lightweight pedestrian bridge across a narrow gorge. The goal of this project was to minimize the materials used for the bridge while ensuring safety of the pedestrians. 

Below in the image, the top left option shows the truss design I took inspiration upon, the Pratt truss. The Pratt truss allows for designs to cut down on material cost, is good at handling and distributing downward load, and is easily manufacturable.

![truss examples]({{ "/assets/images/truss-examples.jpg" | relative_url }}){: .inline-image-c style="width: 400px;"}

Calculations and FBDs with maximum vertical load of 30 kN and pin and roller supports

![bridge fbd]({{ "/assets/images/bridge-fbd.jpg" | relative_url }}){: .inline-image-c style="width: 500px;"}

Calculation of member forces is shown below. To represent distributed load, each bottom joint receives 4.286 kN of load.

![force member fbd]({{ "/assets/images/force-member-fbd.jpg" | relative_url }}){: .inline-image-c style="width: 500px;"}

In the image below shows the calculations for each force member, as well as a table containing all of the values of the force in each member and their load type.

![force member calculations]({{ "/assets/images/force-member-calculations.jpg" | relative_url }}){: .inline-image-c style="width: 900px;"}

![force member data]({{ "/assets/images/force-member-data.png" | relative_url }}){: .inline-image-c style="width: 400px;"}

The red highlighted column shows the highest tensile force that a truss member experiences, and the blue highlighted column shows the highest compression force that a member experiences.

Calculations for max stress of structure with FOS of 45, minimal square cross sectional area for trusses, and buckling analysis.

NOTE: the factor of safety currently is a very high amount, and will be further explained in the future consideration section down below. 

![factor of safety, stress and buckling calculations]({{ "/assets/images/fos.jpg" | relative_url }}){: .inline-image-c style="width: 700px;"}

As a requirement, the bridge cannot deflect more than 25 mm. Unit force analysis for deflection is shown below, solving for the minimal cross sectional area that would allow for deflection no more than 25 mm.

![unit loading fbd]({{ "/assets/images/unitloadfbd.jpg" | relative_url }}){: .inline-image-c style="width: 600px;"}

![unit loading calculations]({{ "/assets/images/unitloadingcalcs.jpg" | relative_url }}){: .inline-image-c style="width: 600px;"}

![Amin unit loading]({{ "/assets/images/unitloadingA.jpg" | relative_url }}){: .inline-image-c style="width: 900px;"}

The A<sub>min</sub> came out to be 0.0000791 m<sup>2</sup>. Correspondingly, the side lengths were 0.0089 m. This number was a lot smaller than the minimal cross section calculated earlier from the tensile load, so the area calculated earlier will be used for our trusses.

For weight concerns, all trusses will be constructed with structural steel, and the walkway will be built with douglas-fir wood with a density of 510 kg/m<sup>3</sup>. Below shows final weight calculations and bridge design.



![final bridge]({{ "/assets/images/finalbridge.jpg" | relative_url }}){: .inline-image-c style="width: 600px;"}

![bridge weight]({{ "/assets/images/bridgeweight.jpg" | relative_url }}){: .inline-image-c style="width: 600px;"}

The final weight of the bridge came out to be 9515.02 kg, which puts it in the lightweight steel pedestrian bridge category.

Future Considerations:

The factor of safety (FOS) was amplified as a FOS of 2 would lead to an extremely small cross sectional area. In the future, more materials should be considered so the factor fo safety is in a reasonable range with a realistic cross sectional area. In addition, sealants should also be considered for the bridge to account for any thermal expansion/contraction.
