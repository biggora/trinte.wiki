**[Back to Documentation](https://github.com/biggora/trinte/wiki)**

### Table of contents
* [Create Default Application](#create-default-application)
* [Create Application with session support](#create-application-with-session-support)
* [Create Application with authorization support](#create-application-with-authorization-support)

#### Create Default Application

      # Create application
      $ trinte -i HelloWorld     
      # intall dependencies              
      $ cd HelloWorld && npm -l install        

      # generate scaffold
      $ trinte -g crud User active:bool name email password
      # running server
      $ trinte -s                              

   - Browse your application to [http://localhost:3000](http://localhost:3000)

### Create Application with session support

      $ trinte -i HelloWorld --sess



### Create Application with Authorization support

      $ trinte -i HelloWorld  --auth



**[Back to Documentation](https://github.com/biggora/trinte/wiki)**
