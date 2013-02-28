**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

How to create Model via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a Model](#empty-model)
* [Create a Model with fields](#fields-model)

<a name="command-format"></a>
### Command format
      format: trinte script create-model [model name] [field(s)]

<a name="empty-model"></a>
### Create a Model

      // Create Post Model
      $ trinte script create-model Post
      or the same
      $ trinte g model Post

<a name="fields-model"></a>
### Create a Model with fields

      // create User Model with fields name, email, password, active: Boolean
      $ trinte script create-model User name email password active:boolean
      or the same
      $ trinte g model User name email password active:boolean

Generated files, path like that:
```
    .
    |
    `-- app
        `-- models
            |-- Post.js
            `-- ...
```
**[Back to Documentation](https://github.com/biggora/trinte/wiki)**