### Welcome to the _ChitChat_ wiki!

### Tech stack

* Server - Java 11, Spring Boot, JUnit5, Maven
* Client - ReactJS, StompJS, SockJS, React Testing Library, Node, NPM
* Packaging, Infrastructure - Python 3, Docker, Terraform, AWS
* For dependency versions, see [Dependency Graph](https://github.com/mohankapil3/chit-chat/network/dependencies)

### Steps for building application from scratch and deploying in to AWS

1. Create default AWS VPC (if doesn't exist already).
2. Create one self-signed certificate (use CN=chit-chat.com) and add it in to ACM.
3. Execute scripts lying in directory "infrastructure/aws/terraform" (terraform plan, apply) using terraform client. This will build Beanstalk environment and ECR registry.
4. Build application using "local-build.py" and push resulting docker image in to ECR (created in step above). This python script invokes NPM and Maven build tools.
5. Update script "infrastructure/aws/Dockerrun.aws.json" with correct ECR image URL and deploy application in to Beanstalk environment.
6. Wait for deployment to complete, copy URL from Beanstalk environment page and access application on HTTPS. As certificate is self-signed, browser will complain about insecure connection (NET::ERR_CERT_AUTHORITY_INVALID).


