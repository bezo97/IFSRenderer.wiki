# Generate a basic star field and nebula
## 3D Spherical Plants
This tutorial takes the well known and beginner-friendly spherical plants from the good old 2D into the third dimension, and the results that can be achieved with relatively little are absolutely stunning! Here's a little example...
![preview](https://github.com/baeldin/IFSRenderer_nebula_tutorial/blob/main/tutorial_preview.png?raw=true)
We start by emulating the basic structure of two iterators with just a spherical transform, but we also need an affine for each one (the triangle/two arrows known from Apophysis, Chaotica, Fratorium or Fractron9000). So what used to be a single iterator now consists of a pair of iterators, one affine and one spherical. Each affine is only linked to its spherical (it basically acts as pre-affine), and each spherical is linked to both of the affines. We also hide the affines (by clicking on the eye). This isn't necessary, but it more clearly emulates the 2D version. Feel free to keep them visible or add additional links between the iterators or even with themselves (right click) to try out how it affects the image!

The loop should look as follows:
![](https://github.com/baeldin/IFSRenderer_nebula_tutorial/blob/main/basic_loop.png?raw=true)

Just like with 2D spherical plants, the spherical transform itself doesn't need to be changed, but I'll provide you with some starting values for your affines just to give you an idea of how this works out. Select your first affine and change the values for translate and rotate:
![](https://github.com/baeldin/IFSRenderer_nebula_tutorial/blob/main/affine_1.png?raw=true)