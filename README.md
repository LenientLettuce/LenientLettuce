# Hi, I’m Lenient Lettuce

I’m a final year computer science student. I love building machine learning systems, and have a soft spot for theoretical computer science.

Once something works, my favorite question is “Where does it break?” A model can trace a solar filament beautifully and still mistake two filaments for one. A faster algorithm can save time, but how much accuracy does it cost? I like digging into those questions with experiments and a bit of math.

I also love games that where you can outthink your opponent. So we built one where you can peek into the future before you take your turn.

## Selected projects

### [Solar Filament Segmentation](https://github.com/LenientLettuce/SolarFilamentComp)

How much of the Sun do you need to look at to find a filament? And can you do it from scratch? These turned out to be the two questions we asked, and then tried to answer through this project for a Kaggle Competiton.

We built **The Nightmare Spell** to trace individual filaments in full-resolution images of the Sun. It finds the likely centerlines of filaments and adjusts the contrast around them so faint details stand out.

In [one experiment](https://github.com/LenientLettuce/SolarFilamentComp/blob/main/EXPERIMENTS.md) on 106 validation images, those regions covered just **8.79% of the solar disk** but captured **97.64% of the pixels** researchers had marked as filaments. Widening the regions fourfold brought that up to 99.59%, but now we were adjusting over a third of the Sun.

### [Laplace Sim](https://github.com/LenientLettuce/LapLacesDemon)

If society determined you to be a criminal because of your circumstances, before you committed any crime, is it fair to prosecute you? This is part of my broader essay on determinism seen through the lens of Laplace's Demon which you can [read here](https://nightlynukes.substack.com/p/creating-god?r=614z3d&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true)

You can set up a city and watch it evolve in 3D. Behind the React and TypeScript interface, a Python model explores how socioeconomic conditions relate to crime in the simulated city.

### [Earth Mover’s Distance](https://github.com/LenientLettuce/Approximating-Earths-Mover-Dist)

Imagine two piles of sand shaped differently. What’s the cheapest way to turn one into the other if you pay for every grain you move and how far you move it?

That’s the idea behind Earth Mover’s Distance. And it is an incredibly important cost metric used in many fields of computer science. We tried to see how we can approximate this distance in lower than quadratic time. The fun part for me is seeing when a shortcut pays off. This [Python benchmark](https://github.com/LenientLettuce/Approximating-Earths-Mover-Dist/blob/main/benchmark.ipynb) compares exact and approximate algorithms on speed and accuracy as the inputs grow.

### [Welp, Time To Die.](https://lenientlettuce.itch.io/welp-time-to-die)

You’ve lined up the perfect attack. Then you preview the turn and realize you’re about to swing at thin air.

That’s the idea behind our Unity prototype. You can preview the action before committing to a move, giving you a chance to rethink your move and your strategy, as without it you will not be able to win.

Created by Erum Naushad, Syed Muhammad Abbas, and Mustafa Hussain.

[View on itch.io](https://lenientlettuce.itch.io/welp-time-to-die) · [Browse the C# code](https://github.com/LenientLettuce/Welp-Time-To-Die--Game-Dev)
