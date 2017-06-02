## Our Goal Mobile Layout

From our HTML code now, It looks nice on our desktop. Let's try to resize down to the mobile size. To see what will be happened, if we use it on the phone. 

![First TestonMobile](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-testmobile.png)

Our columns are GONE !!!!. That's because none of our columns are applied or work with a small device or below 992 pixels screen wide. How to fix this, please get along with me. 

Our Goal for mobile will look like picture below 

![Goal-AllSize](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-Goal-Allsize.png)

We don't really need to display an image on small screen and also to do with features on horizontal space. But, we need to have a feature  **Book Today!** on its own row. Since that is a more important thing.

## Designing for all Size Screens

| Grid Size     | Grid Class   | Offset Class     | Screen Size |  Device Type    |
| ------------- |:------------:| ----------------:|------------:|----------------:|
| Extra Small   | .col-xs-*    | .col-xs-offset-* |  < 768px    |  Mobile         |
| Small         | .col-sm-*    | .col-sm-offset-* |    768px+   |  Tablet         |
| Medium        | .col-md-*    | .col-md-offset-* |    992px+   |  Laptop/Desktop |
| Large         | .col-lg-*    | .col-lg-offset-* |   1170px+   |  Big Desktop    |
