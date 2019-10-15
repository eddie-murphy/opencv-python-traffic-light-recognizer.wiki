Welcome to the opencv-python-traffic-lights wiki!

How It Works:
I’ll use image 10 as a demonstration of how my solution works:

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture01.png)

First, I split the original image into left and right hand sides to make it easier to segment the two traffic lights. I later realized this approach fails if there are multiple traffic lights on one side. I no longer crop the images according to the new directions. 

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture02.png)

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture03.png)


I then apply mean shift segmentation to the image. I realized that some sort of smoothing might have been a good idea before this but I never implemented smoothing. 

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture04.png)
![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture05.png)

I now create a grayscale version of the image for edge detection but as I later realized, I believe the canny function has a built-in grayscale conversion in it. 

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture06.png)

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture07.png)

Then I use canny:
![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture08.png)
![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture09.png)

Now I find the contours in the image. I found that findContours on the edge version of the image worked better than findContours on the grayscale version of the image. 

I then look for circular regions within the image. 

Side Note:
I tried the hough circle function however I found the parameter values I was given it were magical numbers and highly unstable ones at that. Slight variations in the values created widely different results. And using the tweaked values from one image on another image seemed to result in poor results. I definitely spent too much time trying to get hough circle detection to work. 

I settled on use the minEnclosingCircle function instead. And while I did have to tweak certain conditional values, I found the results were far more repeatable and stable. 

End of side note. 

Again, I am now finding circular regions within the image. I use the minimum enclosing circular region function to find regions that can be enclosed by a circle. 

I compare the region inside the minimum enclosing circle to a “perfect” filled-in circle region generated from the radius and center of the minimum enclosing circle. I use the matchShapes function to compare the two. 

I also calculate the mean intensity of the region inside the minimum enclosing circle. 

I then run a conditional statement on the circular region that takes in values of the size of the radius of the minimum enclosing circle, the mean intensity value, and the matchShape value. Ideally, I have a range of expected radius from testing, and expect the mean intensity to be somewhat high for an illuminated traffic light, and I expect the match shape value to be pretty good for an almost circular traffic light. 

However, the parameters for this conditional statement are not as stable as I would like and required a lot of tweaking. I think it works better than the hough circle approach I mentioned earlier, however, I doubt my code works on other images outside of the 14 image data set. 

Plotting the found circular regions for the left image ( I did not run this on the right side):

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture10.png)