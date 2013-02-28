**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

How to create View(s) via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a View](#empty-view)
* [Create a View with namespace](#namespace-view)

<a name="command-format"></a>
### Command format
      format: trinte script create-view [view name]

<a name="empty-view"></a>
### Create a View
    $ trinte script create-view Post
    or the same
    $ trinte g view Post

Generated files, path like that:
```
    .
    |
    `-- app
        `-- views
            `-- posts
                |-- index.ejs
                `-- ...
```
<a name="namespace-view"></a>
### Create a View(s) with namespace
    $ trinte script create-view admin#User
    or the same
    $ trinte g view admin#Post

Generated files with namespace, path like that:
```
    .
    |
    `-- app
        `-- controllers
            `-- admin
                `-- posts
                    |-- index.ejs
                    `-- ...
```
**[Back to Documentation](https://github.com/biggora/trinte/wiki)**
