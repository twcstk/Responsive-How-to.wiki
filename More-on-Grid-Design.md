## Grid Refactoring

If we take a look into our code at this stage. You can see it's difficult to know when new row starts and a little bit hard to read. 

```html
   <div class='container'>
     <div class='col-md-12'> ..... </div>
     <div class='col-md-6'> ..... </div>
     <div class='col-md-6'> ..... </div>
     <div class='col-md-4'> ..... </div>
     <div class='col-md-4'> ..... </div>
     <div class='col-md-4'> ..... </div>
   </div>
```
To clean this up. Bootstrap has a class to fix up this code. It's called the `row` class.

Within in each `row` class, the number of columns adds in here it's always equal to 12. By adding `row` class, we adding special styling (left & right margin 15px) into our row. And we also let Bootstrap know to expected grid within that elements. You want to make sure that a number of columns in each row never exceed 12 column!.
And HTML code is a lot easy to read.

```html
   <div class='container'>
    <div class='row'>
     <div class='col-md-12'> ..... </div>
    </div> 
    <div class='row'>
     <div class='col-md-6'> ..... </div>
     <div class='col-md-6'> ..... </div>
    </div>
    <div class='row'>
       <div class='col-md-4'> ..... </div>
       <div class='col-md-4'> ..... </div>
       <div class='col-md-4'> ..... </div>
    </div>
   </div>
```
## What will happen, if we add number of columns exceed 12 within a row class

**Your Work** 

Let's try to add more columns and see what happened and discuss.

## Designing With Grids

When designing with grids, there is no limitation of elements that span equal number of columns. eg. `col-md-6` 
 `col-md-6` or `col-md-4` `col-md-4` `col-md-4`. 

One of very popular proportion for size, It's 9 columns and 3 columns. So below is how's it look like on the browser.

![93-Full](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-93-full.png)

We've seen this ratio (9:3) quite often for the Blog. On the last three columns, it is an area for a sidebar. 

The elements of content on the left and sidebar in each row will very close to each other. They need padding between them. 

![83pad](https://github.com/twcstk/Responsive-How-to/blob/master/images/bootstrap-83-pad.png)

Instead of creating an empty column using `col-md-1` between them. Bootstrap has `col-md-offset-*`. By `*` is a giving number of column(s) (from 0 - 12) that to be padding to the left of it's column.  

```html
   <div class='container'>
      <div class='row'>
         <div class='col-md-12'></div>
     </div>
      <div class='row'>
         <div class='col-md-8'></div>
         <div class='col-md-3 col-md-offset-1'></div>
      </div>
   </div>
```



