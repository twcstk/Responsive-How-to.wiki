## What is Typography?

From Wikipedia "_Typography is the art and technique of arranging type to make written language legible, readable, and appealing when displayed._"

In a Web world, we're generally concerned with Font. Including what Font, the Size, the Style, the positions, the color and how to make them work together. If we take a look at our workshop page now. You will notice that the page didn;t use our browser font. That's because Bootstrap.css file that we included. It overrides our font used on the page.

```css
   body {
    font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
    font-size: 14px;
    line-height: 1.42857143;
    color: #333;
    background-color: #fff;
  }
```
This css overriding our font family("Helvetica Neue") and change font color to Dark Gray (color:#333) for the whole page. 
## To overrride Typography of page 
There are 2 ways
1. Use tag that changes the typography of the page. Eg. `<H1>` tag, the font size is bigger than normal.
1. Use some typography of CSS classes that Bootstrap provided

Now, let's try to know more about some typography CSS classes from Bootstrap

#### Using the `.lead` Typography Class 

Let's see how can we make our lead text stand out more from our main section of the page.

```html
   <div class='row'>
      <div class='col-md-6'>
       <h2>The Fastest Way to Responsiver</h2>
       <p>Make your way to responsive ....</p>
      </div> ...
   </div>
```


 

