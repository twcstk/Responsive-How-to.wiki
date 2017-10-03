### Adding Interactivity to Our Button

**Problem to solve**
*  When we click on the button, the `.collapse` class should be removed from navigation.
```html
      <button type='button' class='navbar-toggle'>
          <span class="sr-only">Toggle navigation</span>
          <span class='icon-bar'></span>
          <span class='icon-bar'></span>
          <span class='icon-bar'></span>      
      </button>
      
      <ul class=" nav navbar-nav navbar-right collapse navbar-collapse">
         <li><a href='tickets.html'>Tickets</a></li>
         <li><a href='stations.html'>Stations</a></li>
         <li><a href='about.html'>About</a></li>
      </ul>
```