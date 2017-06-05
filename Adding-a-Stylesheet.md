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
   <div class='row features'>
      <div class='...'>
         <i class='glyphicon glyphicon-inbox'></i>
         <h3>Book Today!</h3> 
      </div>
       ...
   </div>
```
**css/main.css**
```css
   .feature .gylphicon {
      font-size: 32px;
    }
```

#### Changing the Icon Color
We can set our color with icon same as font color.
**css/main.css**
```css
   .feature .gylphicon {
      font-size: 32px;
      color: red;
    }
```

#### Cleaning up our Footer
One part of the page that we haven't look into just yet. It's a footer.
Bootstrap provides some classes to make working with lists easier

 


