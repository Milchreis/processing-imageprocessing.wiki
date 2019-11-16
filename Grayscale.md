# How does it work?

The grayscale transformation is very easy. A pixel is gray if each color channel (red, green, blue) have the same value. That means each color has the same amount and the pixel is just a brightness value from black to white. 

This implementation multiplies each channel with a different factor. The factors are given by the [ITU-R BT.709-Standard](https://en.wikipedia.org/wiki/Rec._709) for HDTV. The green channel has the biggest factor. That means the green channel has the biggest influence for the gray image. The calculated "color" value in the rgb variable is set to each channel. 

```java
rgb = (int) ((((p >> 16) & 0xFF) * 0.2125) + (((p >> 8) & 0xFF) * 0.7154) + ((p & 0xFF) * 0.0721));
rgb = (rgb << 16) | (rgb << 8) | (rgb);
```

In that way you will get an grayscale image weighted by the color channels.

 - [Sourcecode](https://github.com/Milchreis/processing-imageprocessing/blob/master/src/milchreis/imageprocessing/Grayscale.java)
 - [Wikipedia](https://en.wikipedia.org/wiki/Grayscale)