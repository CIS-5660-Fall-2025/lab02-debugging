# lab02-debugging

Debugged shader: https://www.shadertoy.com/view/WcXBDl
Team member - Alice Liu

# Bugs I corrected
- syntax error of vec instead of vec2: Shadertoy compiler highlighted the error for me.
- wrong uv was passed into the raycast function: spheres were centered at the left bottom.
- wrong aspect ratio division inside raycast: the spheres looked squashed. 
- wrong reflection direction: I looked at each component making up the color/shading, which was a mix of base material + specular reflection. When I just looked at specular reflection, it looked wrong.
  I then found that the direction of the reflection's ray was calculated using eye and nor instead of dir and nor. 
- too few iterations when ray marching: the floor looked pixelated. 
# Setup 

Create a [Shadertoy account](https://www.shadertoy.com/). Either fork this shadertoy, or create a new shadertoy and copy the code from the [Debugging Puzzle](https://www.shadertoy.com/view/flGfRc).

Let's practice debugging! We have a broken shader. It should produce output that looks like this:
[Unbelievably beautiful shader](https://user-images.githubusercontent.com/1758825/200729570-8e10a37a-345d-4aff-8eff-6baf54a32a40.webm)

It don't do that. Correct THREE of the FIVE bugs that are messing up the output. You are STRONGLY ENCOURAGED to work with a partner and pair program to force you to talk about your debugging thought process out loud.

Extra credit if you can find all FIVE bugs.

# Submission
- Create a pull request to this repository
- In the README, include the names of both your team members
- In the README, create a link to your shader toy solution with the bugs corrected
- In the README, describe each bug you found and include a sentence about HOW you found it.
- Make sure all three of your shadertoys are set to UNLISTED or PUBLIC (so we can see them!)
