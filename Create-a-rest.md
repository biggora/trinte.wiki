**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

How to create Controller via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a RestFul](#empty-rest)
* [RestFul routes](#routes-rest)
* [RestFul queries](#response-rest)


<a name="command-format"></a>
### Command format
      format: trinte -g rest [rest name] [field(s)]

<a name="empty-rest"></a>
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

Add routes in `/config/routes.js`
```js
       map.namespace("v1",function(v1){
           v1.resources("users");
       });
```
<a name="routes-rest"></a>
will provide the following routes:

    method    route                          controller#action         helper method
    ---------------------------------------------------------------------------------
    GET       /v1/posts                      v1/posts#index            pathTo.v1_posts()
    GET       /v1/posts/:id                  v1/posts#show             pathTo.show_v1_post(post)
    POST      /v1/posts                      v1/posts#create           pathTo.create_v1_posts()
    GET       /v1/posts/new                  v1/posts#new              pathTo.new_v1_post()
    GET       /v1/posts/edit/:id             v1/posts#edit             pathTo.edit_v1_post(post)
    DELETE    /v1/posts/:id                  v1/posts#destroy          pathTo.destroy_v1_post(post)
    PUT       /v1/posts/:id                  v1/posts#update           pathTo.update_v1_post(post)
    DELETE    /v1/posts                      v1/posts#destroyall       pathTo.destroy_v1_posts()

<a name="response-rest"></a>
### RestFul queries

```
 >> GET /users

<< HTTP/1.1 200 OK
```

**[Back to Documentation](https://github.com/biggora/trinte/wiki)**