**[Back to Home](https://github.com/biggora/trinte/wiki)**

[Created Application](https://github.com/biggora/trinte/wiki/Created-Application)

### Application configuration

`/config/configuration.js`

```js
module.exports = {
    port : 3000,
    session: {
        maxAge : 8640000,
        key : "trinte",
        secret : "Web-based Application"
    },
    parser : {
        encoding : "utf-8",
        keepExtensions : true
    } ...
```

### Database configuration

`/config/database.js`

```js
module.exports = {
    db: {
        driver     : "mongoose",
        host       : "localhost",
        port       : "27017",
        username   : "",
        password   : "",
        database   : "trinte-dev"
    } ...
```

**[Back to Home](https://github.com/biggora/trinte/wiki)**