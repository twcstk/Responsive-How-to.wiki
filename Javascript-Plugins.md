## Navigation in Extra Small Mode

When we change side to extra small our navigation looks really bad as the picture below:

![XS Bad Naviate](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-xs-navigation.png)

In an extra small size, we cannot have a brand title and navigation list on the same horizontal row. Instead,  we need to find a way to make a better use of our vertical space. Maybe we should do something with our navigation to have it collapsible. Only show it when someone wants it. 

### Our Existing Navigation 

Here's the navigation we had built so far. it has a `.navbar` with a `.container` inside of it.

```htm
<div class='navbar navbar-default navbar-static-top'>
  <div class='container '>
      <a href="/" class="navbar-brand">Begining With Bootstrap</a>
      <ul class=" nav navbar-nav navbar-right">
         <li><a href='tickets.html'>Tickets</a></li>
         <li><a href='stations.html'>Stations</a></li>
         <li><a href='about.html'>About</a></li>
      </ul>
  </div>
</div> 
```
### Collapse Our Navigation 

By adding `.collapse` class will hide an element in all resolutions.
```html
<ul class=" nav navbar-nav navbar-right collapse">
         <li><a href='tickets.html'>Tickets</a></li>
         <li><a href='stations.html'>Stations</a></li>
         <li><a href='about.html'>About</a></li>
</ul>
```
How do we only hide it only in extra small mode ? 
### Showing Our Navigation For larger Screens
The `.navbar-collapse` class will only hide the nav in extra small mode.
```html
<ul class=" nav navbar-nav navbar-right collapse navbar-collapse">
 ...
</ul>
```
Our navigation shows up for small screens and abov, but hidden in extra small mode.