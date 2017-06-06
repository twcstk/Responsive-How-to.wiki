#### Let's improve our Main Section
Now, for this chapter  -let's see how can do to make it even better.

Let's focus on the main section. How can we make it stand out for this section?

![Main Section](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-mainsection.png)

In the whole section, content in a paragraph already improves using `.lead`.But, these buttons are a bit plain too.
Those buttons are kind of "call to action" for entire of this page. But, soon that we will do is. To encourage people to click on them. Here is our code that we will look at

```html
   <div class='row'>
      <div class='col-md-6'>
        <h2>The Fastest Way to Responsiver</h2>
        <p class='lead'>Make your way to responsive ....</p>
        <button type='button'>Take the Tour</button>
        <button type='button'>Book Tickets Now</button>
      </div> ...
   </div>
```
This row contain a header a lead text a button and images to show up when larg size of screen. The entrie row should be stand out quite a bit from another row. One way to make it a bit stand out more is to use Bootstrap `.well` class. It will give a nice inset effect on entire row.

```html
   <div class='row well'>
      <div class='col-md-6'>
        <h2>The Fastest Way to Responsiver</h2>
        <p class='lead'>Make your way to responsive ....</p>
        <button type='button'>Take the Tour</button>
        <button type='button'>Book Tickets Now</button>
      </div> ...
   </div>
```
Please modify your code and check this out from your browser. 

To make it stand out even more, we can specify a bit **more padding** in the element. By adding a `.well-lg` class to it. Similarly, if part of the page needs a less padding, you can use **`.well-sm`** to decrease the padding around the `.well`.

Now our main section much more stands out than before. The Background color and round corner are cleaned addition to our page. But, those button seems to look like don't belong to a page.

#### Now let's improving button

Below here is HTML for the button so far. And they look slightly different for each browser. To use Bootstrap style them to let them look the same across all browser. We will add a Bootstrap  `.btn` class to the button.

```html
    <button type='button' class='btn' >Take the Tour</button>
    <button type='button' class='btn' >Book Tickets Now</button>
```
If you look at your page now. They look completely different. They have some padding around and nice gray background. However, nothing happen when the mouse hovers over them.

#### Making Our Button Larger

We can change the size of buttons by adding `.btn-lg` class. This will cause the button with larger font and add a little bit more padding to them.

```html
    <button type='button' class='btn btn-lg' >Take the Tour</button>
    <button type='button' class='btn btn-lg' >Book Tickets Now</button>
```

There are few other button sizes that we can use as well. Including `.btn-xs` `.btn-sm` and `.btn-lg`. These sizes should b a little bit familiar. Because of the same sizes that we use follow the grid. 

The same way, we started designing from medium size screen. That's the default for the button as well. If you don't specify a button size. You can assume that you just use a **medium size**.

**One important thing** here. Again, adding multiple classes to a button. This is similar how we add multiple classes when we were working with _glyphicon_ eariler. Each additional class as you need style to a button, combining them to create intended apprearing. 

#### Specify Color to button

We can change the background and text color of buttons by adding another class.

```html
    <button type='button' class='btn btn-lg btn-default' >Take the Tour</button>
    <button type='button' class='btn btn-lg btn-primary' >Book Tickets Now</button>

```

For "Take The Tour" button, we will use `.btn-default`. Indicating that this is a normal button on the page without any additional meaning to it.

For a "Book Today!" button, That's actually primary action of the page that we want everyone to click when they come to our site. So we will use `.btn-primary` class

Now, If we check this our from the browser, we'll see the "Take The Tour" buttons has a white background. But, "Book Ticket Now" has a blue background and it's draw attend when visited the page.

For a color button, Bootstrap didn't limit to only 2 colors. Bootstrap provides us a handful of other colors that we can work with.

`.btn-default`  `.btn-primary`  `.btn-success` `.btn-info` `.btn-warning` `.btn-danger`
![btn-color](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-btn-color.png) 

For above button styles are characterized by the color rather than their extension. It depends on the intention to use it. For instance, If you need people to click the button on launch the RocketBus, it probably to use `.btn-danger`. Because it 's potential to be a dangerous action. Likewise, If you want people to be comfortable submit an order, you may use `.btn-success`

Now, If you check result from the browser and resize your browser to an extra-small size. You'll noticed that everything work fine and look nice for draw you attention to the page.
