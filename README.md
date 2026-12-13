# Zijing Yang

I'm an undergraduate in Electronic Information Engineering at Tianjin University. I work with Prof. Taku Komura at the University of Hong Kong's CGVU Lab.

I study how robots can learn dexterous manipulation from video. One question I'm interested in is how accurately we need to reconstruct human hand motion for a robot to reproduce a grasp.

[Research homepage](https://yangzijing0601.github.io/)

## Selected projects

### [MiroHand](https://github.com/miro-dynamics/mirohand) | Core contributor

MiroHand reconstructs both hands in 3D from first-person video. My work focused on recovering hand motion in the world frame as the camera moves.

- Curated 177,980 clips from eight datasets for pretraining and supervised fine-tuning.
- Refined MANO hand poses using 2D keypoints, learned pose priors, and temporal constraints.
- Aligned hand and scene depth estimates with camera trajectories from ViPE to recover metric wrist trajectories. Built evaluation tools for both camera and world coordinates.

[Inference code and model weights](https://github.com/miro-dynamics/mirohand#model-zoo) | [Technical blog and world-space demos](https://mirod.ai/en/blog/mirohand-1-0)

### DexCatch | Core developer

At Linkerbot, I built a vision-guided system that picks up strawberries and places them in trays in a specified orientation. I estimated the direction of each strawberry's tip and automated hand-eye recalibration to compensate for camera movement.
