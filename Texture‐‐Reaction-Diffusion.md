This node takes two textures and performs a number of reaction diffusion steps before returning the resulting textures to the rest of the tree. This node captures its inputs on the first frame and then iterates on them returning an output each frame. Tex is a clouds texture. Texture is distorted noise texture.
[[/images/Textures/ReactionDiffusion/tree.png|ALT TEXT]]

The output for A follows.

[[/images/Textures/ReactionDiffusion/A.png|ALT TEXT]]

The output for B follows.

[[/images/Textures/ReactionDiffusion/B.png|ALT TEXT]]
 
When adjusting the values in this node it is easy to make the reaction quickly use up one of the reactants. See [https://mrob.com/pub/comp/xmorphia/pearson-classes.html](https://mrob.com/pub/comp/xmorphia/pearson-classes.html) for a classification of reaction diffusion systems. This should also give some guidance for selecting values for kill(k) and feed(f).