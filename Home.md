## Welcome to the _ChitChat_ wiki!

### Steps for building application from scratch and deploying in to AWS

1. Create default AWS VPC (if doesn't exist already).
2. Create one self-signed certificate (use CN=chit-chat.com) and add it to ACM.
3. Download terraform client and execute scripts lying in directory "infrastructure/aws/terraform" (terraform plan, apply). This will build Beanstalk environment and ECR registry.
4. Build application using "local-build.py" script and push resulting docker image to ECR (created in the step above).
5. Update script "Dockerrun.aws.json" with correct ECR image URL and then deploy application in to Beanstalk environment created above.
6. Wait for deployment to complete, copy URL from Beanstalk environment page and access application on HTTPS. As certificate is self-signed, browser will complain about insecure connection (NET::ERR_CERT_AUTHORITY_INVALID).


