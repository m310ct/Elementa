# Elementa

[中文](README.md)

All I wanted was an infinite sheet of scratch paper for doing math.

Then I drew a triangle and wanted to drag one of its vertices around. And if I could do that, why not draw a line segment from that vertex to a point on a parabola and see how its length changes as I drag the other end along the curve?

I kept adding things. You can now take derivatives, calculate integrals, plot polar curves and play around with complex numbers.

At one point I had a radius rotating around the unit circle. I measured the angle θ and typed `sin(θ)` to plot a sine wave next to it.

I got a horizontal line going up and down.

Which, come to think of it, was exactly what I asked for. At any given moment θ is just a number. What I wanted to plot was `y = sin(x)`. What I wanted to watch was the point `(θ, sin(θ))` moving along it.

I named it after Euclid’s *Elements*. The two circles and the triangle you see when you first open the app are from the first proposition in Book I.

## Download

[macOS · Apple silicon](https://github.com/m310ct/Elementa/releases/download/v0.1.0-alpha.6/Elementa-0.1.0-alpha.6-mac-arm64.dmg) / [Windows · x64](https://github.com/m310ct/Elementa/releases/download/v0.1.0-alpha.6/Elementa-0.1.0-alpha.6-Windows-x64.exe)

On macOS, open the disk image and drag Elementa into Applications. On Windows, run the EXE directly.

This is the first public build. The Mac app isn't notarized. The Windows build is unsigned and I haven't tried it on a Windows machine yet. You may see a warning about the publisher.

## Try this

I've been playing around with the complex plane lately.

1. Press `Y` on a blank board and click **Complex**.
2. Leave `w = z²` and `z = 1 + 2i` as they are. Click **Plot**. You should see `w = -3 + 4i` on the right.
3. Drag the point on the left once around the origin. How many times does the point on the right go around? If you have a second monitor, click **Window ↗** and move the second plane over there.

For scratch work, use `P` to write, `V` to move things around and `J` to measure. Press `?` for the rest. Elementa works offline and saves your boards locally. Use `⌘S` or `Ctrl+S` to make a backup.

If you find a bug, [open an issue](https://github.com/m310ct/Elementa/issues). If a calculation looks wrong, please include the problem and how you worked it out. I'd like to try it myself.

A year ago today was an important day.<br>
去年的今天是重要的日子
