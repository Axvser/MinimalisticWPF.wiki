### V4.7.0 - pre

（1）The following example shows how to make existing properties of a window automatically load animations based on the current theme, and the window looks different when the mouse hovers over the window under different themes

![](https://s3.bmp.ovh/imgs/2025/04/01/82c5b3d196f1ba1b.png)

（2）Note that this all assumes that you leave the constructor declaration entirely to the library.Of course, the internal logic of the constructor can be extended, and you don't have to worry about removing the default constructor causing problems.And, it will intelligently build multiple constructors for you.

![](https://s3.bmp.ovh/imgs/2025/04/01/b4ed671a906b7505.png)

（3）As before, you can set some automatic dependencies through Style, so the theme and hover effects can be further changed

![](https://s3.bmp.ovh/imgs/2025/04/01/250120625644e9f7.png)