## Our Goal for Mobile Layout

From our HTML code now, It looks nice on our desktop. Let's try to resize our browser to the mobile size. To see what will be happened, if we use it on the phone. 

![First TestonMobile](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-testmobile.png)

Our columns are GONE !!!!. That's because none of our columns are applied or work with a small device or below 992 pixels screen wide. How to fix this, please get along with me. 

Our Goal for mobile will look like picture below 

![Goal-AllSize](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-Goal-Allsize.png)

We don't really need to display an image on the small screen and also to do with features of horizontal space. But, we need to have a feature  **Book Today!** on its own row. Since that is a more important thing.

## Designing for all Size Screens

Bootstrap grid system work across multiple devices with a below table. 
* You can have a different layout for each specific screen size. 
* It's great for specifying the minimum width for elements which made layout used on many phones. 
* If no others size overrides the `col-xs-*` category. its impact is felt across all screen sizes.

| Grid Size     | Grid Class   | Offset Class     | Screen Size | Device Type    |
| ------------- |:------------:| :---------------:|------------:| ---------------|
| Extra Small   | .col-xs-*    | .col-xs-offset-* |      0px+   | Mobile         |
| Small         | .col-sm-*    | .col-sm-offset-* |    768px+   | Tablet         |
| Medium        | .col-md-*    | .col-md-offset-* |    992px+   | Laptop/Desktop |
| Large         | .col-lg-*    | .col-lg-offset-* |   1170px+   | Big Desktop    |

So, now let start modify our page for mobile as well.

## Adding Grids for Extra Small Screens

One way to do that with our features in a page, We could use the extra small grids, but there is a bit problem about readability which too small.

```html
   <div class='row'>
      <div class='col-xs-4'>
         <h3>Book Today!</h3>
      </div>
      <div class='col-xs-4'>
         <h3>Go Anywhere</h3>
      </div>
      <div class='col-xs-4'>
         <h3>RocketBus&reg;</h3>
      </div>
   </div>
```
The result of rendering will hard to read the content.

![cantread](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-xs4-cantread.png) 

We can do better than that. As our design goal (as the Goal picture above) need to have **Book Today!** more interesting and have 10 columns and have 1 column offset before. And the rest of features will have 6 columns for an extra small device. 

So, from the requirements above - we put below code to structure the content as need. And let see what its look from your browser.

```html
     <div class='col-sm-4 col-xs-12' >
       <h3> Book Today!</h3>
     </div> 
     <div class='col-sm-4 col-xs-6' >
       <h3> Book Today!</h3>
     </div> 
     <div class='col-sm-4 col-xs-6' >
       <h3> Book Today!</h3>
     </div> 
```
**The Book Today!** is on a different row when you test on extra small size. But it took up all 12 column. We still need to improve it by making it stand out a little bit more. 

### Centering Feature for Extra Small Screens
This will center thsis column giving it a column of spacing on each side.

```html
     <div class='col-sm-4 col-xs-10  col-xs-offset-1' >
       <h3> Book Today!</h3>
     </div> 
     <div class='col-sm-4 col-xs-6' >
       <h3> Book Today!</h3>
     </div> 
     <div class='col-sm-4 col-xs-6' >
       <h3> Book Today!</h3>
     </div> 
```
Let's test it. Now you will see **Book Today!** nis centering on the screen. And it has empty 1 column in a left & right. **Go Anywhere** and **RocketBus** has 6 column to take it on an entire row.

**Import thing to know here:** We used only 11 columns to accomplished the centering concept. There is one column on the right wasn't use. And remember the order of class items does not matter.

### Overriding Offset for Small Screen
If we preview the page again in a small mode. We will see features that don't look like our expected. 

![override](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-override.png)

It's because `col-xs-offset-1` is being applied to "small" AND "Medium" AND "Large" resolution. So wee need to remove offset from small resolution upward. The code are below

```html
       <div class='col-sm-4 col-xs-10  col-xs-offset-1 col-sm-offset-0' >
       <h3> Book Today!</h3>
     </div> 
     <div class='col-sm-4 col-xs-6' >
       <h3> Book Today!</h3>
     </div> 
     <div class='col-sm-4 col-xs-6' >
       <h3> Book Today!</h3>
     </div> 
```
Next we will do hidding the image. !