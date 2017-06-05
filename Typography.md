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

Below here is part of the relevant part. The paragraph below `<h2>` tag where we describe our main page idea. 
This sentence is not a header, but we do to make it stand out more than other paragraphs tag in this page.

```html
   <div class='row'>
      <div class='col-md-6'>
       <h2>The Fastest Way to Responsiver</h2>
       <p>Make your way to responsive ....</p>
      </div> ...
   </div>
```

Let's see how can we make our lead text stand out more from our main section of the page.

```html
   <div class='row'>
      <div class='col-md-6'>
       <h2>The Fastest Way to Responsiver</h2>
       <p class='lead'>Make your way to responsive ....</p>
      </div> ...
   </div>
```
This was a bit increase a font-size in a way. And it also has a little more space around the element.

#### Centering Text

Let's center the text of our featured items.

```html
   <div class='row text-center '>
      <div class='...'>
       <h3>Book Today!</h3>
       <p>Lorem Ipsum is simply dummy text of the printing and typesetting ....</p>
      </div> 
      ...
   </div>
```

![text-center](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-text-center.png)

#### Add up Glyphicons

Now, we would like to add an icon into our feature title using Bootstrap. The Bootstrap comes with 200 icons to use named **"glyphicons"** 
There is font folder that came with Bootstrap. In that directory is an entire library of icons. 
```
bootstrap/
├── css/
├── js/
└── fonts/
    ├── glyphicons-halflings-regular.eot
    ├── glyphicons-halflings-regular.svg
    ├── glyphicons-halflings-regular.ttf
    ├── glyphicons-halflings-regular.woff
    └── glyphicons-halflings-regular.woff2
```
The font is a mapping of character code of some font images. Eg. code 41 might be a character "A". But to use glyphicon , you don't need to know code of icon. Bootstrap provided you a class for use each icon.

![glyphicons](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-glyphions.png)

Icons classes should only be sed on elements that contain no text content and have no child elements. For standard practice for using glyphicon, we are use the `<i>` tag for our icon instead of using `<img>` tag.

```html
     <div class='...'>
       <i class='glyphicon glyphicon-inbox'></i>
       <h3>Book Today!</h3>
       <p>Lorem Ipsum is simply dummy text of the printing and typesetting ....</p>
     </div> 
```
by it class adding only `'glyphicon` will not show anything. We will need to specify which icon to use as example above. This is a pattern to use gyphicon in bootstrap. 

And for the rest of all featured 

```html
     <div class='...'>
       <i class='glyphicon glyphicon-inbox'></i>
       <h3>Book Today!</h3>
     </div> 
     <div class='...'>
       <i class='glyphicon glyphicon-random'></i>
       <h3>Go Anywhere</h3>
     </div> 
     <div class='...'>
       <i class='glyphicon glyphicon-send'></i>
       <h3>RocketBus&reg;</h3>
     </div> 
```
But, when we go to browser  and see icons were very small. Why ?
If you remember how bootstrap set our font-size, it is 14 px. We need to bump this up. How to do it ?