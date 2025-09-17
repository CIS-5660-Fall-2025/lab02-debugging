# lab02-debugging

Team: Marcus Hedlund, Chris Yuen

For this lab we started by forking a broken shader and then practiced debugging to get it looking more like a reference gif we had of what the final shader would look like ([Starting Code](https://www.shadertoy.com/view/flGfRc), [Final Gif](https://user-images.githubusercontent.com/1758825/200729570-8e10a37a-345d-4aff-8eff-6baf54a32a40.webm)). 

Here is a link to our debugged shader and below are the steps we took:
[Final Corrected Shadertoy](https://www.shadertoy.com/view/tclfDX)

To start the shader only produced a black screen.
![image1](images/Image1.png)

The first bug we solved was in the main image function changing vec uv to vec2 uv2. This was pretty simple to locate because the compiler was already highlighting this issue with the code. That left us with the following shader output: 
![image2](images/Image2.png)

From here in the same main image function we noticed that the line we had just edited assigned a value to uv2, but this was never used. Later, the function used the old uv when raycasting so we changed this from raycast(uv, dir, eye, ref) to raycast(uv2, dir, eye, ref) and improved the shader output:
![image3](images/Image3.png)

Finally we saw that the current output looked like it was stretched horizontally so we explored functions where we were adjusting our pixel scaling or resolution somehow and found in the raycast function that it was setting H *= len * iResolution.x / iResolution.x which we fixed to be H *= len * iResolution.x / iResolution.y so it properly scaled the resolution.

![image4](images/Image4.png)
From there our shader notably did not have reflections on the spheres or floor. This lead us to look for issues in the code under the "Specular reflection applied to all surfaces" comment, where we found that the reflect function was taking in reflect(eye, nor) instead of reflect(dir, nor). 

![image5](images/Image5.png)
After this adjustment we spent some time comparing the images and found that the floor in the reference extended further out into the horizon than ours did. This likely meant that we weren't casting the rays far enough to detect those intersections and in the march function in the code we adjusted our for loop from going until i < 64 to instead go until i < 256 which got us to our final output:

![image6](images/Image6.png)