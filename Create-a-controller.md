### Create a empty controller
    $ trinte script create-controller Post
    or the same
    $ trinte g controller Post

### Create a controller with actions
    $ trinte script create-controller Post index create edit delete
    or the same
    $ trinte g controller Post index create edit delete

Generated files, path like that:
```
    .
    |
    `-- app
        `-- controllers
            |-- PostController.js
            `-- ...
```
### Create a controller with namespace and actions
    $ trinte script create-controller admin#Post index create edit delete
    or the same
    $ trinte g controller admin#Post index create edit delete

Generated files with namespace, path like that:
```
    .
    |
    `-- app
        `-- controllers
            `-- admin
                |-- PostController.js
                `-- ...
```