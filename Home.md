Welcome to the opencv-python-traffic-lights wiki!

How It Works:
I’ll use image 10 as a demonstration of how my solution works:

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture01.png)

First, I split the original image into left and right hand sides to make it easier to segment the two traffic lights. I later realized this approach fails if there are multiple traffic lights on one side. I no longer crop the images according to the new directions. 

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture02.png)

![](https://github.com/eddie-murphy/opencv-python-traffic-lights/blob/master/imagesforwiki/Picture03.png)