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

_Because we want our elements here in the navigation to be determined by its content rather than by a grid system._

We will see how that allows us to build more flexible navigation throughout this section.  

```html
  <div class='container '>

      <h1>Begining With Bootstrap</h1>
 
 </div>
```
We'll start our navigation with some of the links that are already in our footer.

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

#### Step 1 Make change <H1> tag to <a> tag

By Convert `H1` tag to link to link to our home page. (index.html) 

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
#### Step 2 Use Bootstrap navbar-brand class 

Add class `.navbar-brand` into `a` tag. This Bootstrap class specifies that the text or images represented your brand and will be position way over to the left side of the page.  If you check in your browser now, our link elements and navigation brand are at least on the same line. 

`.navbar-brand` is a great place for you to put your site logo as well. And it's a common pattern at the very top of your left corner of your website, link back to your homepage. And it's a place that people will have the first look when they visit the page.

#### Step 3 Remove all bullet from unorder-list.

To clean up the bullet from the link, One easy way to use component `.nav` in `<ul>` element. This will add padding and define for all items are links.

```html
  <div class='container '>
      <a href='/' class='navbar-brand'>Begining With Bootstrap</a>
      <ul class='nav'> ...  </ul>
    </div>
  </div>
```