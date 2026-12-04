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

To start with the bridge analysis, I drew a free body diagram of of the bridge including the vertical reaction forces due to pin and roller supports, and a downward load of 30kN, which is the maximmum vertical load of the bridge from the weight of pedestrians and others. 

I also calculated the reaction force, and they are of equal magnitude due to the symmetry of the truss design.

![bridge fbd]({{ "/assets/images/bridge-fbd.jpg" | relative_url }}){: .inline-image-c style="width: 500px;"}

Then, to figure out all the member forces, I used method of joints to calculate the internal force of each member and whether they were in compression or tension. 

To represent distributed load, each bottom joint receives 4.286kN of load (representing 30kN spreading evenly across the 7 bottom joints).

![force member fbd]({{ "/assets/images/force-member-fbd.jpg" | relative_url }}){: .inline-image-c style="width: 500px;"}

In the image below shows the calculations for each force member, as well as a table containing all of the values of the force in each member and their load type.

![force member calculations]({{ "/assets/images/force-member-calculations.jpg" | relative_url }}){: .inline-image-c style="width: 900px;"}

![force member data]({{ "/assets/images/force-member-data.png" | relative_url }}){: .inline-image-c style="width: 400px;"}

The red highlighted column shows the highest tensile force that a truss member experiences, and the blue highlighted column shows the highest compression force that a member experiences.


![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
