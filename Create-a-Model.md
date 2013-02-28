How to create Model via [CLI](http://en.wikipedia.org/wiki/Command-line_interface) [TrinteJS MVC](http://www.trintejs.com/)

## Table of contents
* [Command format](#command-format)
* [Create a Model](#empty-model)
* [Create a Model with fields](#fields-model)

### Command format
  format: trinte script create-model [model name] [field(s)]

### Create a Model
      // Create Post Model
      $ trinte script create-model Post
      or the same
      $ trinte g model Post

### Create a Model with fields
      // create User model with fields name, email, password, active: Boolean
      $ trinte script create-model User name email password active:boolean