# "Main" Effects

These effects generally take over a render and don't always play nicely with others.  Feel free to remix as necessary!

**Note**:  the `randArray` function simply returns a random choice from a supplied array.

## Pointillism

Samples the image and draws objects (squares, circles, or points) over the image.  Can result in a nifty pointillism/smeary effect.

### Usage

Options:

* `Pointillism-Mode`: draws points as squares or circle objects
* `Pointillism-Direction`: direction to smear objects
* `Pointillism-Size`: relative size of the points objects
* `Pointillism-Life`: lifetime of smear for objects
* `Pointillism-TrailOff`: maps the radius/size of the point object to its remaining lifetime when smearing

```
features = {
  Pointillism-Mode: randArray(['square', 'circle']),
  Pointillism-Direction: randArray(['left', 'right', 'up', 'down']),
  Pointillism-Size: randArray(['small', 'medium', 'large']),
  Pointillism-Life: randArray(['long', 'short', 'random']),
  Pointillism-TrailOff: randArray([true, false]),
};

sk = drawPoints(sk, features, royalties);
```
### Examples

Circular points: 

![Circle points](https://i.imgur.com/U6hm5LE.jpg)

Square points:

![Square points](https://i.imgur.com/UfkFWPW.png)


## Turtle

Creates a set of particles that "turtle"-draw over the image leaving a trail behind (think Logo).  The trail can given a shadow to amp up the effect. 

### Usage

Options:

* `TurtleNumber`: number of turtle objects (few, average, many)
* `TurtleSize`: relative size of the turtle object
* `TurtleVarySize`: will the turtle change its size as it walks
* `TurtleJagged`: will the turtle's path have randomness as it walks

```
features = {
  TurtleNumber: randArray(['few', 'average', 'many']),
  TurtleSize: randArray(['small', 'large']),
  TurtleVarySize: randArray([true, false]),
  TurtleJagged: randArray([true, false]),
};
sk = turtle(sk, features, royalties);
```

### Examples

![Example 1](https://i.imgur.com/4vkyXYs.png)

![Example 2](https://i.imgur.com/BoHF2KN.png)

## Overdrive

Attempts to feather over the image in a vaporwave-like effect.  

### Usage
 
`sk = overdrive(sk, royalties);`

### Examples

![Example 1](https://i.imgur.com/1IMXxwT.png)

![Example 2](https://i.imgur.com/45YcWSo.jpg)

# "Sub" Effects

These effects seem to play nicely with any other effect.  

# Glitchify

Copies multiple regions to induce a glitch-like effect.  Effectively a copy/paste over your base image.

### Usage

Accepts the main `sketch` object and an object of `features`.  Specifying `minimal` will induce a less obstrusive glitch, `maximal` will take over the screen.  Defaults to `minimal`.  Enabling the shadow property will enable canvas shadow drawing (defaulting to `color(20)`).

`sk = glitchify(sk, features);`

The `features` object must contain the following key-value pairs:

```
let density_val = randArray(["minimal", "maximal"]);
let shadow_val = randArray([true, false]);
features = {
  Glitchify-Density: density_val,
  Glitchify-Shadow: shadow_val,
};
```

### Examples

Minimal: 

![Minimal](https://i.imgur.com/r0Qz9NK.jpg)

Maximal:

![Maximal](https://i.imgur.com/CfZw5j1.jpg)

Shadow enabled: 

![Shadow Enabled](https://i.imgur.com/nxSITBW.jpg)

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

Draws one to two feathery circle(s) to the screen with enough randomness to give it the vibe of a vaporwave sunset.  At least, that was the intent.

### Usage

```
let gfx = sk.createGraphics(sk.width, sk.height);
...
overdot(gfx, royalties);
```

### Examples

![Overdot 1](https://i.imgur.com/rZQpmwP.jpg)

![Overdot 2](https://i.imgur.com/ATIc8u5.jpg)

# Blackhole

Attempts to draw a blackhole-like object at the center of the screen to draw the viewer's attention.  

### Usage

```
let gfx = sk.createGraphics(sk.width, sk.height);
...
blackhole(gfx, royalties);
```

### Examples

![Blackhole 1](https://i.imgur.com/CdWVbJP.jpg)

![Blackhole 2](https://i.imgur.com/aejbmds.jpg)