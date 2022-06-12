## Sliceframe

Chop an image into vertical slices

### Examples: 

#### Color the background of the main sketch pink and then slice the image onto it: 

```javascript
    let image = await sketch.loadImage('./assets/samples/flower_girl.jpg')
    let referenceGraphic = sketch.createGraphics(WIDTH, HEIGHT);
    referenceGraphic.copy(image, 0, 0, WIDTH, HEIGHT, 0, 0, WIDTH, HEIGHT);
    sketch.background(225, 0, 100)
    sliceFrame(15, .5, sketch, referenceGraphic, { randomSliceWidth: true }, royalties);
```


<img src="https://user-images.githubusercontent.com/43496244/173207068-8d688c83-6b1f-4cee-b6bf-a0ca3d24dbd0.jpg" width="256">
<img src="https://user-images.githubusercontent.com/43496244/173207953-6984c495-1acf-4c22-928b-8bd4265333b2.png" width="256">

  

#### Make slice 1 pixel wide and using a tiny (3%) vertical offset creates a blur effect:
```javascript
sliceFrame(WIDTH, .05, sk, referenceGraphic, {}, royalties);
```

<img src="https://user-images.githubusercontent.com/43496244/173207068-8d688c83-6b1f-4cee-b6bf-a0ca3d24dbd0.jpg" width="256">
<img src="https://user-images.githubusercontent.com/43496244/173208044-41ed85f8-0360-42aa-819c-906048b8be93.png" width="256">

  

#### Larger vertical offset percent becomes more choppy and disjointed:
```javascript
sliceFrame(WIDTH / 50, 2, sketch, referenceGraphic, {}, royalties);
```

<img src="https://user-images.githubusercontent.com/43496244/173207068-8d688c83-6b1f-4cee-b6bf-a0ca3d24dbd0.jpg" width="256">
<img src="https://user-images.githubusercontent.com/43496244/173208274-18e059b5-00f2-4034-a616-0c3751d893e2.png" width="256">

### Parameters:

#### Input

sliceFrame needs an P5.js Sketch and a graphic to copy to it

#### Output

The Sketch is edited in place  


```javascript
sliceFrame(n, verticalOffsetPct, sk, graphic, options, royalties) 
```

  **n** (int) -> The number of slices to make.  
  **verticalOffsetPct** (decimal) -> The percentage of the height of the screen that the slice will be adjusted by.   
  **sk** (P5 Sketch) -> The main sketch to copy the slices to  
  **g** (PGraphic) -> A PGraphic object used as the source of the sketches  
  **options **(object) -> optional parameters  
  —-_randomSliceWidth_ (boolean) -> Instead of each slice being the same width, it will be a random width  
  —-_minSliceWidth _(int) -> Used with randomSliceWidth  
  **royalties** (object) -> royalties dictionary from the main sketch
