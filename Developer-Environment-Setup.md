# Web and Javascript environment 

The cloud browser is built with Bootstrap and AngularJS.  

* AngularJS is [here](https://angularjs.org/)
* Bootstrap is [here] (http://getbootstrap.com/)
* The starting template came from Angular Seed, available on GitHub [here] (https://github.com/angular/angular-seed)
* Script and html dependencies can be managed via [bower] (http://bower.io/)

You can run a local web server by going to irods-cloud-frontend and running

'npm start'

# Mid-tier environment

## Setup

### Install Grails

Download Grails [here](https://grails.org/download.html), or use the [GvmTool](http://gvmtool.net/) to set up your grails environment.

### (Optional) Install IDE

And IDE is not necessary, the mid tier can be built or run from the command line.  IF an IDE environment is preferred, a nice IDE for grails is SpringSource Tool Suite (eclipse) which can be found [here](https://spring.io/tools/ggts)

Another popular IDE is IntelliJ IDEA, which is [here](https://www.jetbrains.com/idea/)

NetBeans is another popular IDE, and can be found [here](https://netbeans.org/features/groovy/)

Note: use this command in the mid-tier directory to build an eclipse project

`grails integrate-with --eclipse`

### Checkout and build web tier project

You can just run from the terminal by saying

'grails run-app' and it starts on localhost:8080








