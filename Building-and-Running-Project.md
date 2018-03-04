The project is a maven project. Any IDE can run maven or you can use the command line.

First, you need to install nodejs and vue-cli so you will be able to launch the front end application

# Prerequisites

## Java 9
This project uses Spring Boot 2.0 so we can take advantage of Java 9

http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html
Eclipse Oxygen has Java 9 support: https://www.eclipse.org/oxygen/

## MacOSX

```
brew install node
npm install --global vue-cli
```

## Linux

```
sudo apt update
sudo apt install node
npm install --global vue-cli
```

## Windows 
If you do not have choco --> https://chocolatey.org/
You must use elevated CMD (Admin mode) to run any of these commands

```
choco install install nodejs.install
npm install --global vue-cli
```

# Building
Maven install the entire project (run this goal on the parent project which will install both modules)
mvn clean install

# Running
To run both the frontend and backend at the same time: do"spring-boot:run" as maven goal.

To run the two separately, 
Run the main Application.java in openpcm-service
Run "npm run dev" in command prompt in "openpcm-vuejs" folder

Disadvantage to running all together is that frontend errors are not seen since the npm run dev console is hidden

```
frontend: http://localhost:8080
backend: http://localhost:14606

Security is now disabled so skip over the below, once enabled:
backend default username: user
backend default password: [Check your log file the password is generated on startup]
```

# Important
Spring DevTools is on the class path, if you change the code for any of the backend or compile the front end, the application will reload. 

To disable this add a vm argument: 
-Dspring.devtools.restart.enabled=false
For now, each time the app is reloaded there will be a new password, eventually we will add user support and this will be moot.