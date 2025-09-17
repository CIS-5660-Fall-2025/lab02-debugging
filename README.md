# lab02-debugging

Link: https://www.shadertoy.com/view/WfXfWl

Team Members: Yichen Huang, Kevin Du

- Declaration of vec2 uv2, I found this bug since it was a compile error that showed me the line, it was a syntax error and I fixed it by correcting the syntax.
- Passing uv into raycast function.  Someone told me about this and I changed it from uv to uv2 since I didn't notice it.
- Multiplying H by iResolution.x / iResolution.x seemed incorrect and I thought it should be the aspect ratio so I changed it to iResolution.x / iResolution.y.
- To debug reflection, I started by making sure the reflection direction was correct.  I saw that it was wrong since we were reflecting the position, not the direction.
- I saw that the checker floor in the output was a long than my output, but the floor plane was really big, so I increased the march steps from 64 to 256 so the ray could march longer.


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
