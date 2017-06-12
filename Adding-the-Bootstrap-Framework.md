# Adding the Bootstrap Framework
To get Bootstrap acting on our content, we'll need to import a few extra items on our page.

```html
<!doctype html>
<html lang="en">
    <head>
        <title>Begining With Bootstrap</title>
        <link href='css/bootstrap.min.css' rel='stylesheet'>
    </head>
    <body>
       ...
    </body>
</html>
```

And save into index.html. Now, let's see what happen to your web page.
By adding this `<link ...>` tag, we're set on the styling of the web page for now.

But, to get some behavior to our page. We need to add some javascript into the page.

```html
<!doctype html>
<html lang="en">
    <head>
        <title>Begining With Bootstrap</title>
        <link href='css/bootstrap.min.css rel='stylesheet'> 
    </head>
    <body>
       ...

       <script  src="http://code.jquery.com/jquery-3.2.1.min.js"
          integrity="sha256-hwg4gsxgFZhOsEEamdOYGBf13FyQuiTwlAQgxVSNgt4="  
          crossorigin="anonymous"></script>
       <script src="js/bootstrap.min.js"></script>
    </body>
</html>
``` 
>> Now, our page ready for behavior from Javascript.! 
>> But, If you look to your web page, the visual of HTML took the size of the browser. To improve on this we will start using only _bootstrap CSS_ without coding any new CSS to our page.