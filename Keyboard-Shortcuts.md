<table><tr><td>
<h5>Contents</h5>
<ol>
<li><a href="#layer-switching">Layer Switching</a></li>
<li><a href="#shift-key">Shift Key Features</a></li>
<ol>
    <li><a href="#brush-tool">Brush Tool</a></li>
    <li><a href="#rectangle-tool">Rectangle Tool</a></li>
</ol>
<li><a href="#tools-select">Tools Select</a></li>
<ol>
    <li><a href="#brush">Brush</a></li>
    <li><a href="#erase">Erase</a></li>
    <li><a href="#grab">Grab</a></li>
    <li><a href="#rectangle">Rectangle</a></li>
</ol>
<li><a href="#undo-and-redo">Undo/Redo</a></li>
<li><a href="#zoom">Zoom</a></li>
</ol>
</td></tr></table>

# Glossary

Several keyboard shortcuts have been implemented in order to allow an intuitive and rapid way to navigate all of Pixel.js' functionalities. The following glossary lists the currently available ones in alphabetic order.
 
## Layer Switching

In order to change the currently selected layer, it is possible to simply press on the number of the layer. Layers 1 to 5 can be selected by keys `1` to `5` on the keyboard, respectively.  
  
It is also possible to switch layers while painting a line in order to navigate and paint on different layers without lifting a brush stroke. On undo, the whole length of the brush stroke will be removed on all layers it has painted on.

## Shift Key

The `shift` key allows you to force tools to paint in an "exact" way.

### Brush Tool

When pressing the `shift` key while using the brush tool, painted lines will be forced to be straight along the x-axis or y-axis. In order to choose whether it paints horizontally or vertically, simply hold `shift` and move the mouse in the desired direction.  
The moment the `shift` key is release, the brush tool will go back into its default freeform state.

### Rectangle Tool

When pressing and holding the `shift` key while the rectangle tool is selected, rectangles will be forced into squares. On drag, you can observe the size of the square about to be drawn and on release of the mouse button, the square will be appended to the selected layer. 

## Tools Select

Select tools by pressing keys instead of selecting them in the toolbox with the mouse.

### Brush

Press `B` to select.

### Erase

Press `E` to select.

### Grab

Press `G` to select.

### Rectangle

Press `R` to select.

### Select

Press `S` to select.

## Undo and Redo

For MacOS users:

Press `cmd` + `Z` to undo.  

Press `cmd` + `shift` + `Z` to redo.

## Zoom

Diva.js only allows 6 levels of zoom. In order to have a more precise control of pixel selection, it is possible to use browser zoom. 
For MacOS, use `cmd` + `+` to zoom in and `cmd` + `-` to zoom out.

