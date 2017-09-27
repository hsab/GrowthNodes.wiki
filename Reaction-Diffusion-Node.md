A common example of a node tree using this node is:

[[/images/rd_fan.png|ALT TEXT]]

The texture for A and A' is:

[[/images/B_spot1.png|ALT TEXT]]

The texture for B and B' is the default magic texture from blender.

This should produce the following final image for A':

[[/images/img6.png|ALT TEXT]]

Make sure to set the path's for the output images in the save texture nodes.

In general this plugin tries to not modify the inputs to the nodetree. So in this case the Set Nodes just set the image for the next iteration of the node tree but not the Blender Texture or Image.

When adjusting the values in this node it is easy to make the reaction quickly use up one of the reactants. See [https://mrob.com/pub/comp/xmorphia/pearson-classes.html](https://mrob.com/pub/comp/xmorphia/pearson-classes.html) for a classification of reaction diffusion systems. This should also give some guidance for selecting values for kill(k) and feed(f).