# DevOps
### Old EC2
[Link](http://ec2-52-60-168-207.ca-central-1.compute.amazonaws.com:8080/jenkins/)

MSA builds and analysis on admin-screening-service and tech-screening-service
* SonarQube analysis
* JUnit testing
* Slack notifications 


### New EC2
[Link](http://ec2-54-89-224-207.compute-1.amazonaws.com:8080/)

Need to be careful on EC2 running out of memory (due to the number of docker containers that are running)
* Docker images and containers are run here
  * Manually built docker images and built them
  * environment variables:
    * docker run -e 
  * Running in the background (detached state)
    * Include ‘-d’ when running 
* Jenkinsfile scripts to fetch and build microservices
* S3 plugin 
  * deploying angular bundled dist folder (static folder) into an S3 bucket

## Swagger Docs
[admin-screening-service ](https://s3.amazonaws.com/caliber-screening/swagger/admin-screening/Swagger+UI.html)

[tech-screening-service](https://s3.amazonaws.com/caliber-screening/swagger/tech-screening/Swagger+UI.html)


## Resources
[Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/)

[Dockerfile](https://docs.docker.com/engine/reference/builder/#usage)

[Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)




