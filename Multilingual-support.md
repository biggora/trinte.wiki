* [Default language](https://github.com/biggora/trinte/wiki/Multilingual-support#default-language)
* [Dictionaries](https://github.com/biggora/trinte/wiki/Multilingual-support#dictionaries)
* [Translate in Controller](https://github.com/biggora/trinte/wiki/Multilingual-support#translate-in-controller)
* [Translate in View](https://github.com/biggora/trinte/wiki/Multilingual-support#translate-in-view)

#### Default language

```
    .
    `-- config
        `-- locales
            |-- en.yml
            |-- ...
            `-- ru.yml
```

#### Dictionaries

```
    .
    `-- config
        `-- locales
            |-- en.yml
            |-- ...
            `-- ru.yml
```

#### Translate in Controller

```js
module.exports = {
    ...
    'index': function(req, res, next) {
         var title = res.locals.t('main.title');

    ...
    }
}
```
#### Translate in View

```html
   <h1><%- t('main.title') %></h1>

```

