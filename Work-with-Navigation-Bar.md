We want a way to go from page to page. We already have links in the footer, but we need navigation bar as well.

### Our Goal Navigation
We will build out our navigation to include a few ink and a link to the homepage.

![Navigation Goal](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-navgoal.png)

We would like a title of the page to really stand out. And we really want some important links on the top of the page. So we will be replacing the title of the page. Let's look into our original code below:

```html
  <div class='container '>
    <div class='row'>
      <div class='col-md-12'>
      <h1>Begining With Bootstrap</h1>
      </div>
    </div>
 </div>
```
One major different of navigation is, we have no longer to use a grid in the navigation system. So, we can remove row and grid column out of source code. 

**Why we don't use a grid here?**

`Because we want our elements here in the navigation to be determined by its content rather than by a grid system.`

We will see how that allows us to build more flexible navigation throughout this section.  

```html
  <div class='container '>
      <h1>Begining With Bootstrap</h1>

    </div>
 </div>
```
We'll start our navigation with some of links that are already in our footer.

```html
  <div class='container '>
      <h1>Begining With Bootstrap</h1>
      <ul>
         <li><a href='tickets.html'>Tickets</a></li>
         <li><a href='stations.html'>Stations</a></li>
         <li><a href='about.html'>About</a></li>
      </ul>
    </div>
 </div>
```
Let's check to see ,how it's look like so far....

![Add link](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-nav-step01.png)

If you see from the preview updated page, there are default bullet icon next to unorder-list. We will definitely clean those up. 
1) Convert H1 tag to link to link to our home page. (index.html) 

```html
  <div class='container '>
      <a href='/'>Begining With Bootstrap</a>
      <ul>
         <li><a href='tickets.html'>Tickets</a></li>
         <li><a href='stations.html'>Stations</a></li>
         <li><a href='about.html'>About</a></li>
      </ul>
    </div>
 </div>

```