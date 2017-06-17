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
`.navbar-nav` is in line horizontally style and kind the same as nav-pills. But nav-pills is round border but, navbar-nav is a square border. 

```html


``` 
