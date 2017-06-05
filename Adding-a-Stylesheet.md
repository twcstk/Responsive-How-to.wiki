For styling beyond what Bootstrap offers, we'll need to create a new css file to edit.

```html
<!doctype html>
<html lang="en">
    <head>
        <title>Begining With BootStrap</title>
        <link href='css/bootstrap.min.css' rel='stylesheet'>
        <link href='css/main.css' rel='stylesheet'>
 </head>
    <body>
       ...
    </body>
</html>
```
We will set our style in the `main.css` Stylesheet file, which w 'll add **AFTER** the Bootstrap link. So,  that there's an override.

#### To increasing the Icon Font Size 
We want to style all icons under `.feature` class
```html
   <div class='row feature'>
      <div class='...'>
         <i class='glyphicon glyphicon-inbox'></i>
         <h3>Book Today!</h3> 
      </div>
       ...
   </div>
```
**css/main.css**
```css
   .feature .glyphicon {
      font-size: 32px;
    }
```

#### Changing the Icon Color
We can set our color with icon same as font color.
**css/main.css**
```css
   .feature .glyphicon {
      font-size: 32px;
      color: red;
    }
```

#### Cleaning up our Footer
One part of the page that we haven't look into just yet. It's a footer. Our code of footer will look like below
Please add these below code at bottom of your page as footer your **index.html**

```html
 <div class='footer'>
  <div class='container'>
    <div class='row'>
      <div class='col-sm-4 col-md-3 col-xs-6'>
        <h4>Who We Are</h4>
        <p><i>Begining With Bootstrap</i> is the fastest way to space. <a href='#'>Book your ticket today</a>!</p>
        <p><a href='#'>More About Us</a></p>
      </div>

      <div class='col-sm-2 col-xs-6 col-md-offset-1'>
        <h4>Links</h4>
        <ul>
          <li><a href='#'>Home</a></li>
          <li><a href='#'>Tickets</a></li>
          <li><a href='#'>Stations</a></li>
        </ul>
      </div>

      <div class='col-sm-2 col-xs-6'>
        <h4>Reach Out</h4>
        <ul>
          <li><a href='#'>About</a></li>
          <li><a href='#'>Contact Us</a></li>
          <li><a href='#'>Blog</a></li>
          <li><a href='#'>Twitter</a></li>
          <li><a href='#'>Facebook</a></li>
        </ul>
      </div>

      <div class='col-sm-4 col-md-3 col-md-offset-1 col-xs-6'>
        <h4>Get In Touch</h4>
        <p>Want to get in touch with us?<br/>
           There's a few easy ways.</p>
        <dl>
            <dt>Bangkok, Thailand</dt>
            <dt>+66-2656-1616</dt>
            <dt><a href='mailto:#'>tawatchai@progress.in.th</a></dt>
        </dl>

        <p>Begining With Bootstrap &copy;2017.</p>
      </div>
    </div>
  </div>
</div>
```

![footer](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-footer-bullet.png)

This section is called the "footer" on web page. Let's see about footer, there is a bulltet for our items when we use `ul` tag. It's normal behavior of the web page. But, it's not our really wanted. 

#### How to get-rid-off bullet icon using Bootstrap Class

Below here is code for a section of the footer. 

```html
      <div class='...'>
        <h4>Links</h4>
        <ul>
          <li><a href='#'>Home</a></li>
          <li><a href='#'>Tickets</a></li>
          <li><a href='#'>Stations</a></li>
        </ul>
      </div>

```
We can remove those bullets by adding Bootstrap class `.list-unstyled` 

```html
      <div class='...'>
        <h4>Links</h4>
        <ul class='list-unstyled'>
          <li><a href='#'>Home</a></li>
          <li><a href='#'>Tickets</a></li>
          <li><a href='#'>Stations</a></li>
        </ul>
      </div>

```
![No-bullet](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-footer-nobullet.png)

**NOTE:** And there is another remove-bullet class from Bootstrap, which is `.list-inline` class to show items on horizontally rather than vertically.
