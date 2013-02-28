**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

How to create Scaffold via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a Scaffold](#empty-scaffold)
* [Create a Scaffold with fields](#fields-scaffold)
* [Create a Scaffold with namespace](#namespace-scaffold)

<a name="command-format"></a>
### Command format
      format: trinte script create-all [scaffold name] [field(s)]

<a name="empty-scaffold"></a>
### Create a Scaffold

      // Creates all (model, views, controller, tests)
      $ trinte script generate-all User
      or the same
      $ trinte g crud User

<a name="fields-scaffold"></a>
### Create a Scaffold with fields

      // create User model and etc. with fields: name, email, password, active
      $ trinte script generate-all User name email password active:boolean
      or the same
      $ trinte g crud User name email password active:boolean

 - See all valid field types [here](#field-types).

Generated files, path like that:
```
    .
    |
    `-- app
        |-- models
        |   `-- Post.js
        `-- controllers
        |   `-- PostController.js
        `-- views
            `-- posts
                |-- _form.ejs
                |-- edit.ejs
                |-- new.ejs
                |-- index.ejs
                `-- show.js
```

Add routes in /config/routes.js
```js
    map.resources('posts');
```

<a name="namespace-scaffold"></a>
### Create a Scaffold with namespace

      // create User model and etc. with fields: name, email, password, active
      $ trinte script generate-all admin#User name email password active:boolean
      or the same
      $ trinte g crud admin#User name email password active:boolean

Generated files, path like that:
```
    .
    |
    `-- app
        |-- models
        |   `-- Post.js
        `-- admin
            |-- controllers
            |   `-- PostController.js
            `-- views
                `-- posts
                    |-- _form.ejs
                    |-- edit.ejs
                    |-- new.ejs
                    |-- index.ejs
                    `-- show.js
```

Add routes in /config/routes.js
```js
    map.namespace('admin', function(admin){
        admin.resources("posts");
    });
```
**[Back to Documentation](https://github.com/biggora/trinte/wiki)**