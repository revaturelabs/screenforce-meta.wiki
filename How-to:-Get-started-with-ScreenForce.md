

DISCLAIMER: this How To is designed for the special case where AWS servers are not running.

Initial step:
* Open your preferred terminal 
* Git bash, powershell,cmd, etc.
* Navigate to/create a desired folder which will contain the cloned project.

Installing meta and caliber repositories:
* Install _meta_:
`npm i –g meta`
* Clone meta repository:
`meta git clone <URL to repo>`

Building Angular part of Screen Force Application:
* Navigate to “/screening-ui/”
* Go to appropriate branch, if new to project a new branch should be created.
`git checkout <Branch nam>e>`
`git pull`
* Ex. >git checkout 1902-Mehrab
`git pull`
* Install npm
`npm install`
When installing npm there may be some vulnerabilities that arise, if so simply follow instructions given in terminal.
* Refer to [Setting up AWS access with Amplify](https://github.com/revaturelabs/screening-ui/wiki/Setting-up-AWS-access-with-Amplify) section from screening-ui, then continue to step 4.
* Start local web-server ng serve --open

There are multiple ways to Run applications for this project. 

Building Screening Report Service application using Maven
Navigate to screening-report-service application folder which contains pom.xml file, then use the following command to build spring boot application.
Mvn package or
Mvn install

Running Screening Report Service application with java -jar command:
Assuming the application was packaged as an executable jar file, run the following command:
Java - jar <Path to .jar file>
Ex. java -jar target/screening-report-service-0.0.1-SNAPSHOT.jar
OR 

Running Spring Boot application using Maven
You can use Maven plugin
mvn spring-boot:run

OR 

Running Screening Report Service application using IDE, Eclipse 
If not already installed, Install Eclipse
https://www.eclipse.org/downloads/packages/installer
Open screening-report-service application from local file system
File > Open Files from File System
Navigate to specified application folder and click “finish”
There are two ways to run the application:
Using green “Run” arrow located in the middle of the tools bar:
Included with the green run arrow there is a drop down with options as to what you would like to run your application as.
Select run as Spring Boot App.

Using Project Explorer
Left click on project
Hover over Run As
Select Spring Boot App


Connecting screening-ui and screening-reporting-service:
Find the local address of running spring-boot server.
By default it’s http://localhost:8185/
Modify the environment.ts file address to match this local address.
