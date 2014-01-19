**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

How to create Model via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a Model](#empty-model)
* [Create a Model with fields](#fields-model)
* [Created a Model example](#model-example)
* [Field types](#field-types)

<a name="command-format"></a>
### Command format
      format: trinte -g model [model name] [field(s)]

<a name="empty-model"></a>
### Create a Model

      // Create Post Model
      $ trinte -g model Post

<a name="fields-model"></a>
### Create a Model with fields

      // create User Model with fields name, email, password, active: Boolean
      $ trinte -g model User name email password active:boolean

Generated files, path like that:
```
    .
    |
    `-- app
        `-- models
            |-- User.js
            `-- ...
```

<a name="model-example"></a>
### Created Model example

```js
/**
 *  Define User Model
 *  @param {Object} schema
 *  @return {Object}
 **/
module.exports = function(schema){
    var User = schema.define('user', {
	         active : { type: Boolean },
	         name : { type: String },
	         email : { type: String },
	         password : { type: String }
    });
    return User;
};
```
<a name="field-types"></a>
### Field types
Following are all valid field types.

      String
      Number
      Date
      Boolean
      Text

Learn more on [CaminteJS](http://camintejs.com).

**[Back to Documentation](https://github.com/biggora/trinte/wiki)**