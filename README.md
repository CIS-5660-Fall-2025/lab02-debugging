# lab02-debugging

Name:

Tianhong Zhou

Link:

[ShaderToy](https://www.shadertoy.com/view/wcfBWl)

Bug:

1. vec uv2 = 2.0 * uv - vec2(1.0); -> vec2 uv2 = 2.0 * uv - vec2(1.0);

   There is a warning.

2. raycast(uv, dir, eye, ref); -> raycast(uv2, dir, eye, ref);
   
   Before change this bug, it only shows 1/4 of the full scene, so it must be related to uv.

3. H *= len * iResolution.x / iResolution.y; -> H *= len * iResolution.x / iResolution.x;
   
   Spheres become ellipsoids, must be some ratio error.

4. dir = reflect(eye, nor); -> dir = reflect(dir, nor);
   
   Unable to see reflection, must be related to reflection part.
   
5. for(int i = 0; i < 64; ++i) -> for(int i = 0; i < 256; ++i)

   Unable to see the full floor, must be realted to raymarching distance.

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
