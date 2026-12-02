---
title: "The mathematical paradox of “Gabriel’s horn,” an infinite shape with finite volume"
subtitle: "It is impossible to paint “Gabriel’s horn” because its surface is infinite, but its volume is finite. Could you cover its surface by filling it with paint?"
author: "Manon Bischoff"
date: "2026-12-01"
category: "Math"
read_time: "5 min read"
hero_image: "https://static.scientificamerican.com/dam/asset/9f5a362b-af2f-4a7a-8ccf-94b8747bf865/Gabriel-s-horn.jpg?m=1795541487.651&w=1200"
source_url: "https://www.scientificamerican.com/article/the-mathematical-paradox-of-gabriels-horn-an-infinite-shape-with-finite-volume/"
slug: "the-mathematical-paradox-of-gabriels-horn-an-infinite-shape-with-finite-volume"
---

# The mathematical paradox of “Gabriel’s horn,” an infinite shape with finite volume

*It is impossible to paint “Gabriel’s horn” because its surface is infinite, but its volume is finite. Could you cover its surface by filling it with paint?*

**By Manon Bischoff** | Edited by Evelyn Lamb &bull; **2026-12-01** &bull; 5 min read

![The mathematical paradox of “Gabriel’s horn,” an infinite shape with finite volume](https://static.scientificamerican.com/dam/asset/9f5a362b-af2f-4a7a-8ccf-94b8747bf865/Gabriel-s-horn.jpg?m=1795541487.651&w=1200)

---

The mathematical paradox of “Gabriel's horn,” an infinite shape with finite volume


![WilPic/Shutterstock](https://static.scientificamerican.com/dam/asset/9f5a362b-af2f-4a7a-8ccf-94b8747bf865/Gabriel-s-horn.jpg?m=1795541487.651&amp;w=600)
*WilPic/Shutterstock*


This article is from Proof Positive, our friendly newsletter that explores the joys and peculiarities of math. Sign up today for a weekly math essay and puzzle in your email inbox.

When I have to paint a wall, I tend to buy too little paint. With a gallon of paint, you may cover 400 square feet of wall—assuming you only need one coat. It’s easy to underestimate how much paint is really needed. That’s because we often imagine paint as an infinitely thin, two-dimensional layer. But in reality, it can only be spread to cover a finite area, a fact that underlies the so-called painter’s paradox.

In the 17th century Italian physicist and mathematician Evangelista Torricelli described a geometric object that later became known as “Torricelli’s trumpet” or “Gabriel’s horn.” (The latter is a reference to the archangel Gabriel, who, according to Christian tradition, will blow a very long horn on the Day of Judgment.)

The structure conceived by Torricelli has an infinitely large surface area but a finite volume, an idea that seems counterintuitive to many people.

In fact, Torricelli’s trumpet relates to the painter’s paradox: On the one hand, there is not enough paint in the whole universe to paint it because its surface area is infinite. On the other hand, because of its finite capacity, you can imagine filling it completely with a certain amount of paint—and, in the process, painting the inside of the trumpet’s infinite surface.


## Infinity and a Supposed Paradox


To calculate the volume and area of an object like Torricelli’s trumpet, you can use infinitesimal calculus, which explains how to deal with limits, such as when numbers grow to infinity or become vanishingly small.

Torricelli chose the function f(x) = 1/x for x equal or greater to 1 to graph a starting point for his trumpet.


![The function f(x) = 1/x is the starting point for Gabriel’s horn. Torricelli only used the part of the function where the value of x is greater than or equal to 1 to rotate around the x axis.Amanda Montañez](https://static.scientificamerican.com/dam/asset/d6b24857-6c0c-480d-9ca9-8029b57817e5/gabriels-horn_graphic_primary_d1_TEXT.png?m=1795539852.153&amp;w=900)
*The function f(x) = 1/x is the starting point for Gabriel’s horn. Torricelli only used the part of the function where the value of x is greater than or equal to 1 to rotate around the x axis.Amanda Montañez*


If you rotate this curve around the x axis, you get a figure that resembles an infinitely long horn that gets narrower and narrower.


![After rotating the curve around the x axis, Gabriel’s horn looks something like this.Amanda Montañez](https://static.scientificamerican.com/dam/asset/b7e92b22-76c0-4906-8198-bff87c3c4c80/gabriels-horn_graphic_primary_d2_TEXT.png?m=1795539457.063&amp;w=900)
*After rotating the curve around the x axis, Gabriel’s horn looks something like this.Amanda Montañez*


To calculate the volume of such a figure, you can break it down into an infinite number of narrow strips, whose volumes can be calculated individually and then summed up. This sum of infinitely many strips results in an integral, a kind of infinite sum.

Each narrow strip into which the trumpet is cut resembles a short, truncated cone. But the narrower the strips are cut, the more each strip resembles a cylinder. As it turns out, you can approximate each cone strip with a cylinder for the purposes of calculating volume.

Each cylindrical strip has a volume that is approximated by the product of the area of its circular base multiplied by its height. In this case, the height corresponds to an infinitesimal distance on the x axis that we call dx. The area of a circle is πr2, where π is pi and r is the radius—in this case, the value of the function f(x) at the point x. Because f(x) = 1/x, it follows that r = 1/x. Thus, the volume of a single cylinder is: V = π × dx/x2.

When we integrate this function to calculate the total volume of the trumpet, we find that if the trumpet’s bell has a radius of 10 centimeters, it will hold a mere pi liters despite its infinite length. That is a smaller volume than that of a standard gallon paint bucket!

Another integral shows that the surface area of the figure is infinite. In an idealized mathematical situation, both computations are correct. But how, then, can the painter’s paradox be explained? If you pour a quantity of pi liters of paint into the horn, can you paradoxically color the entire infinite surface?

As is so often the case in mathematics, Torricelli’s trumpet does not translate one-to-one to a real-world situation. Suppose we were to fill it with pi liters of paint. We would find that not everything fits into the horn at all: paint consists of molecules that are tiny but still take up a certain amount of space. The horn, on the other hand, becomes narrower and narrower—so narrow that no paint molecule could fit through it. This means that it is impossible to fill it with a real liquid.

Nevertheless, Torricelli’s trumpet stimulated thought among experts. Mathematicians were able to prove that there is no geometric figure that has a finite area with an infinite volume. Belgian geometer René-François Walter de Sluse found that by rotation of a curve called the cissoid of Diocles about the y axis, he could create a cup that could be made with a finite volume of material but enclose an infinite volume of liquid. He called it a lightweight cup that even the heaviest drinker could not empty.


![De Sluse’s cup is infinitely tall but uses a finite volume of material to build. It encloses an infinite amount of liquid.Amanda Montañez](https://static.scientificamerican.com/dam/asset/4edb9c32-a8d3-4b18-a9bd-e91ccf03ca5e/gabriels-horn_graphic_primary_d3_TEXT.png?m=1795539324.056&amp;w=900)
*De Sluse’s cup is infinitely tall but uses a finite volume of material to build. It encloses an infinite amount of liquid.Amanda Montañez*


This article originally appeared in Spektrum der Wissenschaft and was reproduced with permission. It was translated from the original German version with the assistance of artificial intelligence and reviewed by our editors.

---
### About the Author(s)
*Manon Bischoff is a theoretical physicist and an editor at Spektrum der Wissenschaft, the German-language sister publication of Scientific American.*

*Subscriptions keep this engine running so we can continue to deliver thoughtful, rigorous and independent science journalism to you. In an era of viral misinformation, this work is crucial. If you value what we do, I hope you’ll consider joining us as a subscriber*
