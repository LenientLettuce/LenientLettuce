# Hi, I’m Mustafa Hussain

I’m a computer science student at Habib University. I love building machine learning systems, and I have a soft spot for theoretical computer science.

Once something works, my favorite question is “Where does it break?” A model can trace a solar filament beautifully and still mistake two filaments for one. A faster algorithm can save time, but how much accuracy does it cost? I like digging into those questions with experiments and a bit of math.

I also love games that let you outthink an enemy. So we built one where you can peek into the future before you take your turn.

## Selected projects

### [Solar Filament Segmentation](https://github.com/LenientLettuce/SolarFilamentComp)

How much of the Sun do you need to look at to find a filament? That turned out to be one of my favorite questions from the Kaggle competition.

We built **The Nightmare Spell** to trace individual filaments in full-resolution images of the Sun. It finds the likely centerlines of filaments and adjusts the contrast around them so faint details stand out.

In [one experiment](https://github.com/LenientLettuce/SolarFilamentComp/blob/main/EXPERIMENTS.md) on 106 validation images, those regions covered just **8.79% of the solar disk** but captured **97.64% of the pixels** researchers had marked as filaments. Widening the regions fourfold brought that up to 99.59%, but now we were adjusting over a third of the Sun.

### [Laplace Sim](https://github.com/LenientLettuce/LapLacesDemon)

What happens if you tweak one thing about a city and let it run? That’s the part of Laplace Sim I keep coming back to.

You can set up a city and watch it evolve in 3D. Behind the React and TypeScript interface, a Python model explores how socioeconomic conditions relate to crime in the simulated city.

### [Earth Mover’s Distance](https://github.com/LenientLettuce/Approximating-Earths-Mover-Dist)

Imagine two piles of sand shaped differently. What’s the cheapest way to turn one into the other if you pay for every grain you move and how far you move it?

That’s the idea behind Earth Mover’s Distance. The fun part for me is seeing when a shortcut pays off. This [Python benchmark](https://github.com/LenientLettuce/Approximating-Earths-Mover-Dist/blob/main/benchmark.ipynb) compares exact and approximate algorithms on speed and accuracy as the inputs grow.

### [Welp, Time To Die.](https://lenientlettuce.itch.io/welp-time-to-die)

You’ve lined up the perfect attack. Then you preview the turn and realize you’re about to swing at thin air.

That’s the idea behind our Unity prototype. You can preview the action before committing to a move, giving you a chance to rethink your timing, check your reach, or use knockback to your advantage.

Created by Erum Naushad, Syed Muhammad Abbas, and Mustafa Hussain.

[View on itch.io](https://lenientlettuce.itch.io/welp-time-to-die) · [Browse the C# code](https://github.com/LenientLettuce/Welp-Time-To-Die--Game-Dev)
