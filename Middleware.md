**[Back to Home](https://github.com/biggora/trinte/wiki)**

setup in project `/config/middleware.js`


```js

var useragent = require('express-useragent');

module.exports = function(app, express) {
    app.configure(function() {
        app.use(express.csrf());
        app.use(function(req, res, next) {
            if (typeof req.csrfToken === "function" && req.session) {
                req.session._csrf = req.csrfToken();
                next();
            } else {
                next();
            }
        });
        app.use(useragent.express());
    });
};
```

**[Back to Home](https://github.com/biggora/trinte/wiki)**