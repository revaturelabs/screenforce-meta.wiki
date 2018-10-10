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
* Docker images and containers are run here
  * Manually built docker images and built them
  * environment variables:
    * docker run -e 
  * Running in the background (detached state)
    * Include ‘-d’ when running 
* Jenkinsfile scripts to fetch and build microservices
* S3 plugin 
  * deploying angular bundled dist folder (static folder) into an S3 bucket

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

## UI
The ScreenForce UI is built in Jenkins. This is done through a Jenkinsfile which will pull the repository from a Github branch, build it (ng-import, ng-build --base-href {file-path of S3 bucket}) and then deploy it to the bucket. This will convert our Angular project into static files (in the dist folder) which is integrated easily within S3.

[S3 bucket link](https://s3.amazonaws.com/caliber-screening/jobs/caliber-screen-ui/25/dist/screening-ui-gen/index.html)

## Swagger Docs
[admin-screening-service ](https://s3.amazonaws.com/caliber-screening/swagger/admin-screening/Swagger+UI.html)

[tech-screening-service](https://s3.amazonaws.com/caliber-screening/swagger/tech-screening/Swagger+UI.html)


## Resources
[Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/)

[Dockerfile](https://docs.docker.com/engine/reference/builder/#usage)

[Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)




