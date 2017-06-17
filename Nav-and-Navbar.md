## `.nav` 

Navs available in Bootstrap have shared markup, starting with the base .nav class, as well as shared states. Swap modifier classes to switch between each style.

There are few modifiers for the `.nav` class with modifiers that we can be used throughout a page. or main-navigation or a subnav on your page.

#### `.nav-pills`

```htm
<ul class='nav  nav-pills'> ... </ul>
```

It's created unorder-list on the same line and round corner for each items.
![nav-pills](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-nav-pills-active.png)

#### `.nav-tabs`

```html
<ul class='nav  nav-tabs'> ... </ul>
```
It's created unorder-list on the same line with tab style for each items.
![nav-tabs](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-nav-tabs-active.png)

#### Special Quiz

Let's try other 2 modifiers `.nav-stacked` and `.nav-justified`. What's happening on your browser? 


To make the items present as navigation bar line we use `.navbar-nav` as below 
And to separate the link items from the brand on the right side. We need to manage their position on page by using `.navbar-right`

```html
<ul class='nav  navbar-nav navbar-right'> ... </ul>
``` 
this class will position unorder-list elements on right-hand side.

At the end of this stage our screen will look like  below:

![Nav Only](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-navonly.png)

The navigation still displays same width as a leader text. So, let make it more beautiful by study about `.navbar` 

*** 

#### Navbar

Navbars are responsive meta components that serve as navigation headers for your application or site. They begin collapsed (and are toggleable) in mobile views and become horizontal as the available viewport width increases.

So, we will implement `.navbar` class into <div> to make this tag responsive and collpasable. And make a nice background with `.navbar-default`
  
```html
  <div class='container navbar navbar-default'>
      <a href='/' class='navbar-brand'>Begining With Bootstrap</a>
      
      <ul class='nav navbar-nav navbar-right'> ...  </ul>
    </div>
  </div>
``` 
![navbar-default](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-container-navbar.png)

#### Special Quiz

Let's try `.navbar-inverse`. What's happening on your browser? 

We will use `.navbar-default` for our class. Next, as you can see your navigation looks good, but it doesn't stretch across the entire screen. This looks like content of page (not a navigation bar) and similar to `.well` 

The reason for this behavior is from `.container`. We use `.navbar` and `.navbar-default` within `.container`. To fix this we must create a new `<div>` nested `.container`` inside `.navbar` instead.

```html
<div class='navbar navbar-default'>
  <div class='container'>
      <a href='/' class='navbar-brand'>Begining With Bootstrap</a>
      
      <ul class='nav navbar-nav navbar-right'> ...  </ul>
    </div>
  </div>
</div>
``` 
You will see the navigation bar will stretch across the page from first `<div class='navbar navbar-default'>` tag,. And the content in the navigation still be center on the page from second `<div class='container'>`. 

## Position our Navigation

Bootstrap navigation bar is not required to be at the top of the page. Navigation Bar could be positon in middle of the page or in the bottom. 
The default of navigation bar has four round at corner on it. it's kind like a `.well` element. To 
 
![navbar-default](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-navbar-default.png)

In Bootstrap, there is one more class `.navbar-static-top` to make Bootstrap know that this navigation should be a very top of the page and it also make 4 corners as a rectangle

![navbar-static-top](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootsrap-navbar-static-top.png)

Also, there is class `.navbar-static-bottom` for navigation at the very bottom of the page. And all of the navigation will scroll with the page. 

There are few classes that fixed position as well. It's named  `.navbar-fixed-top` and `.navbar-fixed-bottom`
It will make navigation to stay at the top or bottom all the time. This is very useful when we have a long page.

Notice: When you use fixed position of `navbar`,  the navigation bar will show on top of the content that follows it. To fix  this, you need to add a little padding-top on body for 70px;   

![fixed-top-padding](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-fixed-top-padding.png)


#### Special Quz - What is different between `.navbar` and `.nav` ?
