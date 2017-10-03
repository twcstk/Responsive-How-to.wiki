### Toggling Navigation

We will add a button that will make our navigation links visible only when the user desires it.
```html
  <div class='navbar navbar-default navbar-static-top'>
    <div class='container'>
      <a href="/" class="navbar-brand">Begining With Bootstrap</a>
   
      <button type='button'>Toggle navigation</button>_

      <ul class=" nav navbar-nav navbar-right collapse navbar-collapse">
         <li><a href='tickets.html'>Tickets</a></li>
         <li><a href='stations.html'>Stations</a></li>
         <li><a href='about.html'>About</a></li>
      </ul>
    </div>
  </div>    
```
### Screen Reader Only
Now, You will see your button show on the navbar with text on button. To manage more interactive 
We can hide the long text out using `<span>` tag with `.sr-only` (Stand for - Screen Reader Only)
```html
<button type='button'>
  <span class="sr-only">Toggle navigation</span>
</button>
```
### Navigation Toggles
And to position our button float all the way to the right. We can use `.navbar-toggle` 
Bootstrap has some others ways of floating elements by using helper classes to move elements to left and right. which is `.pull-left` and `.pull-right`.
```html
<button type='button' class='navbar-toggle'>
  <span class="sr-only">Toggle navigation</span>
</button>
```
### Navigation Toggle Icon 
We just need some kind of icon in button and also behavior when its clicked. 

## Alternative 1 
To use glyphicon, but the problem is, It won't scale correctly.
```html
<button type='button' class='navbar-toggle'>
  <span class="sr-only">Toggle navigation</span>
  <i class='glyphicon glyphicon-align-justify'></i>
</button>
```
## Alternative 2
To create new element with the class provied by Bootstrap. In this case , we will create a `<span>` tag and with the class of `.icon-bar`. This class will add a small single horizontal bar. In total we need 3 bar. 
```html
<button type='button' class='navbar-toggle'>
  <span class="sr-only">Toggle navigation</span>
  <span class='icon-bar'></span>
  <span class='icon-bar'></span>
  <span class='icon-bar'></span>  
</button>
```
Now we have toggle navigation button, to display when we change screen to small size. Next we need to put behavior into the button using JavaScript.
