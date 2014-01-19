**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

### Table of contents
* [Create Default Application](#create-default-application)
* [Create Application with session support](#create-application-with-session-support)
* [Create Application with authorization support](#create-application-with-authorization-support)

#### Create Default Application
```
      # Create application
      $ trinte -i HelloWorld     
      # intall dependencies              
      $ cd HelloWorld && npm -l install        

      # generate scaffold
      $ trinte -g crud User active:bool name email password
      # running server
      $ trinte -s                              
```
- Browse your application to [http://localhost:3000](http://localhost:3000)

On initialization directories tree generated, [like that](https://github.com/biggora/trinte/wiki/Directory-Structure)
### Create Application with Session support
```      
      # add `--sess` argument
      $ trinte -i HelloWorld --sess
```
Will be the following changes:
- Add deps to `connect-caminte` module
- Rewrite file `/config/session.js` [code here](https://gist.github.com/biggora/8508814)

### Create Application with Authorization support

      $ trinte -i HelloWorld  --auth

- Add deps to `trinte-auth`, `passport` and `passport-local` modules
- Add file `/config/authorization/local.js` [example](https://gist.github.com/biggora/8509314)
- Rewrite file `/config/routes.js` 

**[Back to Documentation](https://github.com/biggora/trinte/wiki)**
