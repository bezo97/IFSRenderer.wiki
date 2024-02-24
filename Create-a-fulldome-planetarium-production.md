IFSRenderer is capable of exporting so called "dome master" animations that can be projected onto planetarium domes. This short guide is geared towards people with access to a planetarium projection system. Here are the recommended steps and settings to use.

## Step 1 - Create a fractal
  - This is up to you - start from scratch or generate randoms, here's the [Getting Started Guide](Getting-Started-Guide).
  - You may want to look at the [Starfield/Nebula](Starfield-with-Nebula) tutorials for a space-themed fractal.

## Step 2 - Add animations
  - See the [Animations tutorial](Animations) for an introduction.
  - Don't add any camera movement, this helps avoid dizziness feeling in viewers.
  - Avoid too fast movements and flashing lights that may strain the eyes.
  - Set the framerate to between 20-60 FPS.

## Step 3 - Projection settings
  - Set up a square aspect ratio for the image. This is important because the projection only looks correct on square. A good starting point is `4K` (3840x3840) or `8K` (7680x7680) square. To do this, select the `Final` rendering mode in the top-right corner and enter the resolution. (Protip: Edit `ResolutionPresets.json` to add your frequently used setups).
  - In the camera settings (bottom-left panel), set the Projection to `Fisheye` and the Field-Of-View to `90`.
  - Preview the animation and adjust the camera position/orientation: The center of the circle will get projected onto the top of the dome and the edges of the circle will get projected onto the side of the dome.

## Step 4 Export
  - Review the animation export settings as described in the [Animations tutorial](Animations).
  - Don't forget to set the rendering mode to `Final` and rewind the timeline to the beginning.
  - Hit `Export`/`Export animations frames` to select the output folder and let it cook.

Feel free to share your demo on the Discussions forum. And send feedback if you have anything to add to this short guide or need support.