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
