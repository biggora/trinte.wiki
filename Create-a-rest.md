**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

How to create Controller via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a RestFul](#empty-rest)

<a name="command-format"></a>
### Command format
      format: trinte -g rest [rest name] [field(s)]

<a name="empty-controller"></a>
### Create a default RestFul with namespace 

    $ trinte -g rest v1#Post active:bool title content:text created:date author

Generated files, path like that:
```
    .
    |
    `-- app
        |-- models 
        |   `-- Post.js
        `-- controllers
            `-- v1
                `-- PostsController.js
            
```


**[Back to Documentation](https://github.com/biggora/trinte/wiki)**