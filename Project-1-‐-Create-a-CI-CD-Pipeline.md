
The minor project focused on deploying a web application using Docker and creating a CI/CD pipeline with Jenkins, incorporating GitHub Actions for workflow automation. The project involved:

## Workflow

![P1_STEP_TEST_IMG](https://xanderbilla.s3.ap-south-1.amazonaws.com/Semester_V/__assets/P1_Workflow.png)

The workflow describes a process where a developer pushes code to GitHub, which triggers a CI/CD pipeline on an EC2 instance running Jenkins and Docker. This pipeline builds and deploys the application using Docker, and the application is then served to end users through the EC2 instance's DNS address.

### Detailed Workflow


#### Developer to GitHub

- Code Development: The developer writes and updates code on their local development environment.

- Code Commit and Push: Once changes are complete, the developer commits the code to a local Git repository and pushes the changes to a remote GitHub repository.

#### GitHub to Jenkins

- Webhook Trigger: GitHub is configured with a webhook that triggers Jenkins whenever there is a push to the repository. This webhook sends a notification to Jenkins about the new code changes.

- Jenkins Job Triggered: Jenkins receives the webhook notification and starts a predefined job or pipeline for the project.

#### Jenkins on AWS EC2

- EC2 Setup: An EC2 instance running within an Amazon Virtual Private Cloud (VPC) is configured with Jenkins and Docker.

- Pipeline Execution: Jenkins executes the CI/CD pipeline, which includes the following steps:

- Pull Code: Jenkins pulls the latest code from the GitHub repository.

- Build Docker Image: Jenkins uses the Dockerfile in the repository to build a Docker image of the application. The Dockerfile contains instructions for setting up the application environment.

- Run Docker Container: Jenkins deploys the application by running the Docker container on the EC2 instance.

- Deploy Application: The application is now running inside the Docker container on the EC2 instance.

#### EC2 DNS Address to End Users

- Application Serving: The EC2 instance has a public DNS address assigned to it by AWS.

- Accessing the Application: End users access the application by navigating to the EC2 instance’s DNS address in their web browsers. The DNS address resolves to the public IP of the EC2 instance, where the Docker container is running the application.

### Key Points

- **GitHub:** Hosts the source code repository and triggers Jenkins through webhooks when code changes are detected.

- **Jenkins on EC2:** Executes the CI/CD pipeline to build and deploy the application using Docker.

- **Docker:** Provides a consistent environment for the application, ensuring that it runs reliably on the EC2 instance.

- **EC2 Instance:** Hosts the application and provides a public DNS address for user access.

- **AWS VPC:** Provides a secure network environment for the EC2 instance and Jenkins.
This workflow ensures that changes made by developers are automatically tested, built, and deployed to a production environment with minimal manual intervention, leading to a more efficient and reliable software delivery process.

#### Docker Containerization

- **Container Creation:** Built Docker images for the web application, ensuring all dependencies were included.

- **Dockerfile:** Defined the application’s environment and build instructions.

#### Jenkins CI/CD Pipeline

- **Jenkins Configuration:** Set up Jenkins to automate the build, test, and deployment process.

- **Pipeline Definition:** Created a pipeline to specify the stages of the pipeline, including building Docker images, running tests, and deploying the application.
5.5.3 GitHub Actions Integration

- **Webhook Integration:** Utilized GitHub Actions to automate workflows triggered by events such as code pushes and pull requests, integrating with Jenkins for continuous integration.
