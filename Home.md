# DevOps
### Old EC2
[Link](http://ec2-52-60-168-207.ca-central-1.compute.amazonaws.com:8080/jenkins/)

MSA builds and analysis on admin-screening-service and tech-screening-service. SonarQube is setup within this EC2 due to memory space capacity.
* SonarQube analysis
* JUnit testing
* Slack notifications 


### New EC2
[Link](http://ec2-54-210-14-237.compute-1.amazonaws.com:8080/)

This EC2 contains the build for microservices. This includes Spring Cloud Config, Netflix Eureka, Netflix Zuul, admin-screening service, and tech-screening service. The front-end Angular project is also built and deployed in an S3 bucket. Need to be careful on EC2 running out of memory (due to the number of docker containers that are running). Best practice is to stop running containers and then build your jobs.
* Docker images are built here by the Jenkins pipeline and containers for the developer environment are run
  - environment variables:
    - if you include more environment variables with your image, it should be included in the build arguments and integrated by the dockerfile
* Jenkinsfile scripts to fetch and build microservices
  - [Jenkins Pipeline](https://github.com/revaturelabs/screenforce-meta/wiki/Home#jenkins)
* S3 plugin 
  * deploying angular bundled dist folder (static folder) into an S3 bucket

* Test environment containers running for each service
Use the names given here as the naming convention for the services to keep with what the pipeline refers to.
  - screenforce-config
     - uses image revaturedocker/screenforce:screenforce-config
  - screenforce-eureka
     - uses image revaturedocker/screenforce:screenforce-eureka
  - screenforce-zuul
     - uses image revaturedocker/screenforce:screenforce-zuul
  - screening-admin-service
     - uses image revaturedocker/screenforce:screening-admin-service
  - tech-screening-service
     - uses image revaturedocker/screenforce:tech-screening-service
  - there are 5 stopped containers left over from before the dockerfiles were further implemented, these are manually made containers and were kept in case they needed to be studied if the dockerfiles had some inconsistency. They can be removed if the services are all running properly and the dockerfiles are in a stable state.
    - you can examine images with `sudo docker history (image name/id)`
    - For further examining the images you can enter their bash with `sudo docker exec -it (container name/id) bin/ash`
      - alpine based images have their shell in bin/ash, while ubuntu uses bin/bash, keep in mind what the base images of the container you are looking at is.

* If the pipeline build cannot locate container or image for pipeline, use the associated pipeline command directly in the EC2. If this is done you may need to use the place where jenkins pulls the git repos(/var/lib/jenkins/workspace) to properly run the dockerfile or pull the repo yourself to the home directory and build the image from there.

* **Jenkins will run out of space if images are mishandled and you end up with a surplus of dangling images or intermediate containers made in the normal course of docker usage. In this case Jenkins might shut down its own build executors to save space and builds will no longer run.**
   - Use `sudo docker image prune` to clear out images not using a container, this should free up enough space to reactivate Jenkins' build executor
   - Be careful with prune so as to not destroy any containers or images you need as the prune command can be used with images, containers, and volumes
   - https://docs.docker.com/engine/reference/commandline/image_prune/
   - https://docs.docker.com/engine/reference/commandline/system_prune/
   - https://docs.docker.com/engine/reference/commandline/container_prune/
   - https://docs.docker.com/engine/reference/commandline/volume_prune/

## Running locally
If MSA is setup (Spring Cloud Config, Netflix Eureka, Netflix Zuul) in EC2.
To run admin-screening-service and tech-screening-service setup these environment variables:
* SCREENFORCE_CONFIG_SERVER_URL="{insert EC2 url}:8888"
* CALIBER_EUREKA_SERVER_URL="{insert EC2 url}:8761/eureka" 
* Check Gitlab caliber-configurations repository for additional Eureka environment variables.

To setup Spring Cloud Config locally:
* CALIBER_CONFIG_GIT_URI="https://gitlab.com/revalution/caliber-configuration.git"
* CALIBER_CONFIG_GIT_USERNAME={insert Gitlab username}
* CALIBER_CONFIG_GIT_PASSWORD={insert Gitlab password}

To setup Netflix Eureka locally:
* SCREENFORCE_CONFIG_SERVER_URL={Spring Cloud Config server url}

To setup Netflix Zuul locally:
* CALIBER_CONFIG_SERVER_URL="{Spring Cloud Config server url}"
* CALIBER_EUREKA_SERVER_URL="{Netflix Eureka server url}/eureka" 

## Jenkins
The Jenkins pipeline encompasses 6 steps, providing for continuous delivery
* Git Checkout - this will checkout a specific branch from the repository for use in the pipeline.
  - This branch should be changed to reflect the current development branch that DevOps is testing from
  - `git branch: '(branch name)', url: '(repo url)'`
* Maven Package - This runs the maven goals for "clean" and "package".
  - Maven 'package' also runs unit tests so it will fail the build if the Java unit tests do not pass.
* Code Analysis - This runs the SonarQube analysis tool installed on the server for the source code and the compiled binaries of the build.
  - SonarQube will either be running from the project's POM file or the sonar-project.properties file.
  - Currently the Screening Admin Service and the Tech Screening Service use the POM file for sonarqube analysis and JaCoCo to create the test coverage report that sonarqube uses.
  - the pipeline uses the maven goal for sonar to provide for automated detection of sources and binaries, as well as detection of JaCoCo coverage file.
```
  <sonar.projectKey>screenforce:screening-admin-service</sonar.projectKey>
  <sonar.projectName>Screenforce Screening Admin Service</sonar.projectName>
  <sonar.projectVersion>2.1</sonar.projectVersion>
  <sonar.sourceEncoding>UTF-8</sonar.sourceEncoding>
```

* Docker Build - This step stops and removes the old development container and prepares a new image from the Dockerfile in the repository. It is important to tag the new image correctly so that it can be uploaded to the private docker repo.
a typical Docker build will consist of:

  - `sudo docker build --rm -t (repository url):(microservice tag) --build-arg (environment variable) .`
    - '--rm' removes the inbetween containers that docker makes when building the final image, this is crucial for saving space if docker is run after every git push.
    - '-t' is used to properly mark the image to associate it with the private repo.
    - '--build-arg' is needed to be able to pass an environment variable when the image is built. This way the image can be deployed remotely by packaging the necessary environment variable(s) with it. If more than one variable is needed for a build use another --build-arg. These are made to match up with the dockerfile ARG command.

* Docker Push
  - To make the images remotely deployable they get uploaded to a private docker hub repo. Any orchestration setup should be set up to pull and deploy from this repo through the dockerhub webhook in the repository
  - https://hub.docker.com/r/revaturedocker/screenforce/

* Docker Run
  - In addition to building the docker images and pushing them up to the hub repo, the pipeline will also redeploy the test environment that is used from the EC2. 
  - **It is important that certain named images and containers exist or else the build fails when they cannot be found to be acted upon.** If this happens you can manually make the images/containers again using the docker commands through SSH or you can comment out the relevant parts of the pipeline if you fear the new build may be too unstable for even the dev environment.
  - When preparing to build the new image, the pipeline will first stop the currently running container for that service as well as remove it and the associated image. It does this so that it can safely delete the old image while it still has a given name. Docker will move the name to the new image and force us to delete the old image manually if we don't do it here.
```
  stop (service container name)
  rm (service container name)
  rmi (repo URL):(service tag)
```
  - Once the image is created with the proper tags it is then run with a port binding in the test environment

  - `sudo docker run -p (host port):(container port) -d=true --name (consistent name for container) (image name):(image tag)`

    - '-d' makes the container detached, if this isn't included that Jenkins job will hang while it is stuck running the service
    - Container name should be the same as the tag for the service in the repository, to keep convention.

## Log4j2
As of 10/18 , the configuration for log4j2 is as follows:
* to file : TRACE, INFO, ERROR, FATAL and DEBUG
* to console: ALL

In addition, there will be appender that is used to append to socket that looks like this. 
The host value is filled in when docker runs. (This will only work Unix based OS)

**Changes to port has to be reflected in Splunk** 
```
<Socket name="socket" host="${env:SPLUNK_URL}" port="15000">
 <PatternLayout pattern="%p: %m%n" charset="UTF-8" />
</Socket>
```

Rolling Appender is currently used to log until it hits 100MB before it is compressed, with a max of 20 files. After 20, it will start overwriting the files. 
Each file will be stored in a folder based on yyyy-MM.
```
<RollingFile name="trace" fileName="./logs/app-trace.log" 
filePattern="logs/$${date:yyyy-MM}/app-%d{MM-dd-yyyy}-trace.log.gz">
 <PatternLayout>
  <Pattern>%d [%t] %p %c - %m%n</Pattern>
 </PatternLayout>
 <Policies>
 <!-- Ref Trigger Policy of Log4j2 -->
  <OnStartupTriggeringPolicy />
  <TimeBasedTriggeringPolicy />
  <SizeBasedTriggeringPolicy size="100 MB" />
 </Policies>
 <DefaultRolloverStrategy max="20" />
</RollingFile>
```

## UI
The ScreenForce UI is built in Jenkins. This is done through a Jenkinsfile which will pull the repository from a Github branch, build it (ng-import, ng-build --base-href {file-path of S3 bucket}) and then deploy it to the bucket. This will convert our Angular project into static files (in the dist folder) which is integrated easily within S3.

[S3 bucket link](https://s3.amazonaws.com/caliber-screening/jobs/caliber-screen-ui/25/dist/screening-ui-gen/index.html)

## Swagger Docs
[admin-screening-service ](https://s3.amazonaws.com/caliber-screening/swagger/admin-screening/Swagger+UI.html)

[tech-screening-service](https://s3.amazonaws.com/caliber-screening/swagger/tech-screening/Swagger+UI.html)

## JaCoCo/Emma/Sonar Cloud
JACOCO/EMMA

The dependencies for JACOCO should be placed in the pom.xml 
To run the tests you can run the application with Maven Clean or within the terminal where the project is located. 
To do this input ==> mvn clean test
You will need to have your maven installed and integrated into your environments.
To get to the index.html page. Service location\target\jacoco-ut\index.html
Sonar Cloud

The dependencies and plugin should be placed within the pom.xml
To run the tests from the terminal use ==> mvn clean verify -P sonar \-Dsonar.host.url=https://sonarcloud.io \-Dsonar.organization=revaturelabs-screenforce \-Dsonar.login={Login}
Replace {Login} with your specific key or one that is provided to you.


## Resources
[Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/)

[Dockerfile](https://docs.docker.com/engine/reference/builder/#usage)

[Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

[Log4j2](https://logging.apache.org/log4j/2.x/)

[Splunk](http://docs.splunk.com/Documentation)




