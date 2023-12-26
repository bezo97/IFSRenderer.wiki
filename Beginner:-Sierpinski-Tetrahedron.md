This short beginner tutorial shows how to create the [Sierpinski Tetrahedron](https://en.wikipedia.org/wiki/Sierpi%C5%84ski_triangle#Analogues_in_higher_dimensions) in IFSRenderer.  
- Open IFSRenderer, start a new blank fractal (`File/New`) and open the Editor window.
- From the transforms list, click on `Scale Center` to add a new iterator with it. Click 3 more times to place iterators:
<p align="center">
 <img src="https://github.com/bezo97/IFSRenderer/assets/26039350/fdedeac4-80b5-427c-94b5-476934a8e399" width="50%" height="50%"/><br/>
 <i>Initial node arrangement</i>
</p>

- Let's rearrange the nodes a bit (by dragging the top part of nodes), and connect them up in both directions (by dragging between unconnected nodes):
<p align="center">
 <img src="https://github.com/bezo97/IFSRenderer/assets/26039350/2c3fe5a2-cf11-45a4-848f-0bb1e6445fdd" width="50%" height="50%"/><br/>
 <i>Rearranged nodes</i>
</p>

- We'll need the iterators to connect to themselves, just simply click the button with the circular icon on each node:
<p align="center">
 <img src="https://github.com/bezo97/IFSRenderer/assets/26039350/8c93a238-6277-4dd7-97a3-101d17cbe7d4" width="50%" height="50%"/><br/>
 <i>Final node structure</i>
</p>

- The structure is complete, now let's set the transform parameters. You can select an iterator by clicking on it to see its parameters on the right column.
- Set the `Scale` parameter to `0.5` an all 4 iterators. (For exact values, it's easier to just click on the value and type the number instead of dragging the slider.)
<p align="center">
 <img src="https://i.imgur.com/FWbGNXt.png" width="20%" height="20%"/><br/>
 <i>Setting up parameters</i>
</p>

- Set the `Center` parameters on them using these values: `1, 0, 0`, `0, 1, 0`, `0, 0, 1` and `1, 1, 1`. The `Scale Center` transforms will keep pulling the points toward these center points which produces the sierpinski tetrahedron shape.
- And we're pretty much done! Navigate closer in the main window and explore the Sierpinski Tetrahedron - don't forget to use the mouse wheel to adjust the camera movement speed.
<p align="center">
 <img src="https://i.imgur.com/neEzKsK.png" width="50%" height="50%"/><br/>
 <i>Exploring the Sierpinski Tetrahedron</i>
</p>

- A few final tweaks using the gamma slider, the fog effect and camera parameters can make pretty renders:
<p align="center">
 <img src="https://i.imgur.com/C4EQrF9.png" width="50%" height="50%"/><br/>
 <i>Final result</i>
</p>

You've completed the tutorial, but not the artwork! 
- This is a good base for further exploration: try adding new transforms, modify connections, see what each parameter does. Make the artwork colorful by giving a background color and adding a color palette (top of the editor window).
- Make a final render, as described in the [Getting Started Guide](Getting-Started-Guide).
- Post your issues or artwork on the [Forum](https://github.com/bezo97/IFSRenderer/discussions/categories/show-and-tell).