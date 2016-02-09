# User Interface Service

User Interface Service is the user facing application. In fact, it interacts with the user. This service is implemented with [RESTful APIs](https://github.com/introsde-final-project/user-interface-service/wiki/Supported-APIs). It inputs the user choice and obtains respective data from Business Logic Service and Process Centric Service in `JSON`.

#### Structure

**Source Folder (src)**

Possess source code files utilized in this application. 

*ENDPOINT*

Sends request to the Business Logic Service and Process Centric Service and obtains various information about `User` and their respective details.

*MODEL*

Contains java classes which is utilized to customize the user view.

*UserInterface.java*

Responsible to interact with the users of this application.

*Documentation*

Consists API Documentation files.

*ExceptionListener.java*

Used for Exception Handling.

*WebContent*

Consists the files that are required for setup.

`web.xml`

Required for setup.

*Procfile*

Required to run command in Heroku.

*build.xml*

It is a low-level mechanism to package. It compiles and archives source code into a single `jar` file.

*ivy.xml*

Contains description of the dependencies of a module, its published artifacts and its configurations.

*test.log*

Contains Sample Response of some API Requests.

*Report.pdf*

Contains overall report of the application.

#### Program Execution

To Execute:

1. Open the terminal.

2. Go to the root directory of the program.

3. Run `ant start`

To View API Documentation:

1. Go to the folder named `Documentation`.

2. Run `index.html`.
