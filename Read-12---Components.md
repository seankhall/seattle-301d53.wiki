# **ESJ Partials**

* partials come in handy when you want to reuse the same HTML across multiple views
* think of partials as functions
   * they make large websites easier to maintain
   * don't have to go and change a piece of text in every page it appears in
   * will define that reusable bundle of code in a file and include it wherever you need it
* Example of partials in HTML:
```
// (navbar.ejs)
<!-- views/partials/navbar.ejs -->
    <div class="header clearfix">
        <nav>
            <ul class="nav nav-pills pull-right">
                <li role="presentation"><a href="/">Home</a></li>
            </ul>
            <h3 class="text-muted">Node.js Blog</h3>
        </nav>
    </div>
```
```
// (footer.ejs)
<!-- views/partials/footer.ejs -->
    <footer class="footer">
        <p>© 90210 Lawyer Stuff.</p>
    </footer>
```
* any JavaScript or non-HTML syntax you include in your templates is surrounded by <%%> delimiters
   * you could change these delimiters if you really wanted to
* including a partial in EJS is quite straightforward
   * you use: <%-include(PARTIAL_FILE)%> where the partial file is relative to the template you use it in
* Note:
   * the <%%> tags allow us to output the **unescaped** content onto the page
   * important when using the include() statement since you don't want EJS to escape your HTML characters like'<', '>', etc
* Example of homepage template:
```
<!-- views/home.ejs -->
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>Node.js Blog</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
        <style>
            body {
                padding-top: 20px;
                padding-bottom: 20px;
            }
            .jumbotron {
              margin-top: 10px;
            }
        </style>
    </head>
    <body>
        <div class="container">
            <%- include('partials/navbar') %>
            <div class="jumbotron">
                <h1>All about Node</h1>
                <p class="lead">Check out our articles below!</p>
            </div>
            <div class="row">
                <div class="col-lg-12">
                    <div class="list-group">
                      <!-- loop over blog posts and render them -->
                      LIST_OF_POSTS
                    </div>
                </div>
            </div>
            <%- include('partials/footer') %>
        </div>
    </body>
    </html>
```
* Example of post page:
```
<!-- views/post.ejs -->
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>POST_TITLE | Node.js Blog</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
        <style>
            body {
                padding-top: 20px;
                padding-bottom: 20px;
            }
        </style>
    </head>
    <body>
        <div class="container">
            <%- include('partials/navbar') %>
            <div>
                <h2>POST_TITLE</h2>
                <p>by <a href="#">POST_AUTHOR</a></p>
                <p>POST_CONTENT</p>
                <hr>
            </div>
            <%- include('partials/footer') %>
        </div>
    </body>
    </html>
```
* creating and including partials is very straightforward with EJS
* some of the placeholders are:
   * LIST_OF_POSTS
   * POST_TITLE
   * POST_AUTHOR
   * POST_CONTENT
* with placeholders you can pass data from Node + Express application to views in next reading