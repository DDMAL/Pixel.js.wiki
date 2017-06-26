`Pixel.js` has its own set of vocabulary often carried over from `Diva.js`. This section explores the important terms and introduces how the main functionalities of Pixel are implemented. 

Shapes & Paths
-----------
All paint tools in Pixel.js currently rely on the `shape.js`.
## Shapes
Shapes include rectangles, circles, and all forms that are a set shape created on click and drag. 
### Rectangle
Rectangles are implemented by specifying their `x` and `y` offsets and their width and height, and then using `canvas`' `fillRect` method to fill in the shape with colour. 

Viewport & Page
-----------
The `viewport` is known as the whole `Diva.js` window within the browser. 
A `page` refers more specifically to the rendered canvas tiles within the viewport that constitute a page of the loaded background image.
