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
        |   `-- User.js
        `-- controllers
        |   `-- UserController.js
        `-- views
            `-- users
                |-- _form.ejs
                |-- edit.ejs
                |-- new.ejs
                |-- index.ejs
                `-- show.js
```

Add routes in /config/routes.js
```js
    map.resources('users');
```

will provide the following routes:
```
    method  | path                  | controller#action
    GET      /users                   users#index
    POST     /users                   users#create
    GET      /users/new               users#new
    GET      /users/:id/edit          users#edit
    DELETE   /users/:id               users#destroy
    PUT      /users/:id               users#update
    GET      /users/:id               users#show
```

<a name="namespace-scaffold"></a>
### Create a Scaffold with namespace

      // create Post model and etc. with fields: title, message, active
      $ trinte script generate-all admin#Post title message active:boolean
      or the same
      $ trinte g crud admin#Post title message active:boolean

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

will provide the following routes:
```
    method  | path                        | controller#action
    GET      /admin/posts                   posts#index
    POST     /admin/posts                   posts#create
    GET      /admin/posts/new               posts#new
    GET      /admin/posts/:id/edit          posts#edit
    DELETE   /admin/posts/:id               posts#destroy
    PUT      /admin/posts/:id               posts#update
    GET      /admin/posts/:id               posts#show
```
**[Back to Documentation](https://github.com/biggora/trinte/wiki)**