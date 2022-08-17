# "Main" Effects

These effects generally take over a render and don't always play nicely with others.  Feel free to remix as necessary!

## Pointillism

Samples the image and draws objects (squares, circles, or points) over the image.  Can result in a nifty pointillism effect.

**TODO: specify object type and size in signature**

## Turtle

Creates a set of particles that "turtle"-draw over the image leaving a trail behind (think Logo).  The trail can given a shadow to amp up the effect. 

**TODO: specify shadow size, turtle size in signature**

## Overdrive

# "Sub" Effects

These effects seem to play nicely with any other effect.  

# Glitchify

Copies multiple regions to induce a glitch-like effect.  Effectively a copy/paste over your base image.

**TODO: specify percent/num to execute in signature**

### Usage

### Examples

# Dither

Uses a version of [Floyd-Steinberg dithering](https://en.wikipedia.org/wiki/Floyd%E2%80%93Steinberg_dithering) to crunch up your image.  The standard algorithm has been modified to try and be as optimal as possible, given the circumstances. 

### Usage

Accepts any graphics object and the main `royalties` object.  Will overwrite whatever graphics object is passed in.

```
let gfx = sk.createGraphics(sk.width, sk.height);
...
dither(gfx, royalties);
```

### Examples

![Dithered image 1](https://i.imgur.com/nCoYvIu.jpg)

Can induce a drippy, melty effect with the correct input colors:

![Dithered image 2](https://i.imgur.com/ih2yAoj.png)

# Overdot

Draws a feathery circle to the screen with enough randomness to give it the vibe of a vaporwave sunset.  At least, that was the intent.

### Usage

### Examples

# Blackhole

Attempts to draw a blackhole-like object to draw the viewer's attention.  

### Usage

### Examples
