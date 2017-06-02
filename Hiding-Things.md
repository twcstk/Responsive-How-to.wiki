## Hiding Elements using `.hidden-*`

We can hide elements in specific screen size by using `.hidden-*`

```html
   <div class='row'>
     <div class='col-md-6'> ... </div>
     <div class='col-md-6 hidden-sm hidden-xs'>
         <img src='images/.....  />
     </div>
  </div>
```

And see what happened to the image in each your screen size.

## Making Elements Visible using `.visible-*`

And also we can specify a screen size of elements to be visible.

```html
   <div class='row'>
     <div class='col-md-6'> ... </div>
     <div class='col-md-6 visible-md visible-lg'>
         <img src='images/.....  />
     </div>
  </div>
```
And see what happened to the image in each your screen size.