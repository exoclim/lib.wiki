This page covers the stretching of the mesh, which preserves the mesh topology, number of grid points and their connectivity.

# Schmidt transformation

Mesh stretching is achieved through the Schmidt (1977) transformation.
The refined domain (the target face) diminishes in size proportional to the stretching factor, while the opposite face increases proportionally.
Setting up the mesh stretching in LFRic involves two steps: 1) defining the stretching factor and 2) rotating the mesh.

1. The stretching factor $s$ should be defined in terms of the equatorial latitude $\phi$. The formulas for converting between them are as following:\
$$s = \sqrt{\frac{1-sin\phi}{1+sin\phi}},$$\
and\
$$\phi = sin^{-1}\left(\frac{1-s^2}{1+s^2}\right).$$

