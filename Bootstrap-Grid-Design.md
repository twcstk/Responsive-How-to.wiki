## Using class of Bootstrap Grid System

For good starting point of Grid Design, we will start with medium screen size. Bootstrap use `.col-md-*` for denoting the number of columns. 

![class-md](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-class-for-md.png)

Let's look at our code in html. The pattern of coding to manage bootstrap columns is to use an element to wrap on items and put class `col-md-*` as you want to specific number of columns you want. 

```html
<body>
     <div class='container'>
        <div class='cool-md-12'>
          <h1>Begining With BootStrap</h1>
        </div>
        <div class='col-md-6>
           <h2>The Fastest Way to Responsiver</h2>
           <p>Make your way to responsiver in the comfort of your own rocket, elevator or transporter.</p>
           <button type='button'>Take the Tour</button>
           <button type='button'>Book Tickets Now</button>
        </div>
        <div class='col-md-6'>
           <img src='images/Bootstrap-Responsive-workshop.jpg' alt='Begining with Bootstrap' />
        </div>
        ...
    </div>
</body>
```
So, you may see the pattern to develop column grid in Bootstrap. 
***
**Your Work**
Please complete your code for bottom of page on feature part make it 4 columns each.

Your solution through the browser should look like this:

![Solution-chapter3](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-solution-ch3.png)
