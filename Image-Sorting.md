The Sorting.py script passes and fails images on the basis of whether or not they can be used for digitization. For example, say you had the following pictures of the bluestriped fangblenny ([taken from the Fishbase species page](http://www.fishbase.org/summary/SpeciesSummary.php?ID=6071&AT=bluestriped+fangblenny)):

![Smiley](https://github.com/nitlon/spiderfish/blob/master/Images/fail.jpg)
![Good](https://github.com/nitlon/spiderfish/blob/master/Images/pass.jpg)

While the first one shows off his winning smile, most of the fish's body is obscured, it's at an angle, and the image is instead dominated by rocks and coral. In the second image, the fish is clearly laid out, takes up most of the image, and is on a fairly uniform background; this is much better for collecting morphometric data.

Because fish have such a variety of colors and body forms, it isn't feasible to have the computer recognize all types of fishes and sort images that way. Instead, the script uses HSV color histograms of five basic regions of the image -- four corners and the center:

![Corners](https://github.com/nitlon/spiderfish/blob/master/Images/failCorner.png)
![Center](https://github.com/nitlon/spiderfish/blob/master/Images/failCtr.png)

The corners are defined as the four quadrants of the image masked by a central ellipse that is 80% of the height and width of the image. The center is defined by an ellipse that is 50% of the height and width of the image; these parameters can be adjusted in the colordescriptor.py script.

**1. Corner uniformity**  
Many species pictures on Fishbase have relatively uniform, matte backgrounds, especially for posed dead specimens. One easy way to check this is with color histograms of the four corners (x-axis = various HSV bins, y-axis = normalized counts):

![PassCorners](https://github.com/nitlon/spiderfish/blob/master/Images/pass_StrictPassCorner.png)
![FailCorners](https://github.com/nitlon/spiderfish/blob/master/Images/fail_FailCorner.png)


