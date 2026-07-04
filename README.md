## AWS ECS Fargate Deployment with Application Load Balancer

### Project Overview

This project demonstrates how to deploy a containerized web application on Amazon ECS using AWS Fargate and expose it to the internet through an Application Load Balancer (ALB).

The project extends the previous ECR and ECS deployment by introducing load balancing, health checks, and high availability principles commonly used in production environments.

⸻

<img width="2880" height="1800" alt="week18 Architecture" src="https://github.com/user-attachments/assets/c0be88f9-b640-4977-9459-bf1df7dd1d83" />

⸻

### Technologies Used

* Amazon ECS
* AWS Fargate
* Amazon ECR
* Application Load Balancer (ALB)
* Target Groups
* Docker
* Nginx
* IAM
* Security Groups

⸻

### Deployment Steps

Step 1: Build Container Image

Created and updated the application landing page for Week 18.

Verified locally using Docker before deployment.

docker buildx build \
--platform linux/amd64 \
--load \
-t week18-ecr:v2 .

⸻

Step 2: Push Image to Amazon ECR

Created a new ECR repository and pushed the updated image.

docker tag week18-ecr:v2 \
<account-id>.dkr.ecr.us-east-1.amazonaws.com/week18-ecr:v2
docker push \
<account-id>.dkr.ecr.us-east-1.amazonaws.com/week18-ecr:v2

⸻

Step 3: Create ECS Cluster

Created:

week18-cluster

Using: AWS Fargate

⸻

Step 4: Create Target Group

Created a Target Group using:

Target Type: IP Addresses
Protocol: HTTP
Port: 80
Health Check Path: /

Target Group Name: week18-tg

⸻

Step 5: Create Application Load Balancer

Created an internet-facing ALB.

Configuration:

Protocol: HTTP
Port: 80

Connected the ALB to the Target Group.

⸻

Step 6: Create Task Definition

Created:

week18-task

Container image:

<account-id>.dkr.ecr.us-east-1.amazonaws.com/week18-ecr:v2

Container Port:

80

⸻

Step 7: Create ECS Service

Created an ECS Service connected to:

* ECS Cluster
* Task Definition
* Target Group
* Application Load Balancer

Configuration:

Desired Tasks: 2

⸻

Step 8: Verify Target Health

Verified both Fargate tasks successfully registered with the Target Group.

Result:

Healthy Targets: 2
Unhealthy Targets: 0

⸻

Step 9: Verify Application Access

Accessed the application through the Application Load Balancer DNS name.

#### Result

<img width="1440" height="900" alt="Screenshot 2026-07-04 at 4 42 12 AM" src="https://github.com/user-attachments/assets/a2d8718d-1f75-4623-8ea1-78091c58dbd3" />
The application successfully loaded through the ALB and displayed:

⸻

### Challenge Encountered

Application Not Updating After Deployment

The ECS service continued serving an older version of the application even after a new Docker image had been built and pushed.

#### Root Cause

During service updates, I overlooked Task Definition Revision 2, assuming the number represented the desired task count.

Revision 2 still referenced the older container image (v1), so ECS continued launching containers with outdated content.

#### Resolution

- Verified the updated application locally using Docker
- Confirmed the new image (v2) existed in Amazon ECR
- Inspected running ECS tasks and discovered they were still using image v1
- Created a new task definition revision pointing to image v2
- Updated the ECS service to use the latest revision
- Forced a new deployment

After updating the ECS Service to use Task Definition Revision 3 and forcing a deployment, ECS launched new tasks using image version v2 and the ALB successfully served the updated application.

⸻

### Skills Demonstrated

* Docker Containerization
* Amazon ECR
* Amazon ECS
* AWS Fargate
* Application Load Balancer
* Target Groups
* Health Checks
* Service Deployments
* ECS Task Definitions
* High Availability Concepts
* Cloud Troubleshooting
* Container Deployment Lifecycle

### Lessons Learned

- Verify, Don't assume. Task Definition Revisions and Task Counts can have the same number, make sure to verify and not assume

- The most valuable lesson from this project came from a simple misreading. Task Definition Revision 2 means the second version of the deployment blueprint. Selecting the wrong revision caused ECS to launch containers using an outdated image while everything appeared to be working correctly. Always verify which image version a task definition revision is actually referencing before deploying.

- ECS Service Updates Require Explicit Deployment Triggers

- Pushing a new image to ECR does not automatically update a running ECS service. The service must be explicitly updated to reference a new task definition revision, and a forced deployment must be triggered. Without this, ECS continues running containers from the previous revision indefinitely.

- Health Checks Are the Gate Between Deployment and Traffic

- The Target Group health check determined whether Fargate tasks received traffic from the ALB. Both tasks needed to pass health checks before the load balancer would route requests to them. Understanding health check configuration — path, interval, threshold — is essential for reliable ECS deployments.

- Application Load Balancers Eliminate Single Points of Failure

- Accessing an application through a raw task IP means that if the task stops, the application is unreachable. An ALB with multiple Fargate tasks means traffic is distributed, and if one task fails, the ALB continues routing to healthy tasks automatically. This is the fundamental shift from a single container deployment to a highly available one.

- Container Deployment Lifecycle Has Multiple Layers

- A successful ECS deployment requires all of the following to align — a correctly built image, the right architecture, the correct ECR repository, an accurate task definition revision, a properly configured ECS service, a healthy target group, and a correctly configured ALB listener. A mismatch at any layer can cause failures that look unrelated to the actual problem.

### Screenshots

ALB
<img width="2880" height="1800" alt="week18 alb" src="https://github.com/user-attachments/assets/40cab51a-a47b-4f13-b8a7-2a0caaa133fd" />

Cluster showing Services
<img width="2880" height="1800" alt="week18 cluster" src="https://github.com/user-attachments/assets/7a8dfae1-1b44-4bb4-aa58-7fed30b248db" />

Cluster Showing Tasks
<img width="2880" height="1800" alt="week18 task troubleshoot" src="https://github.com/user-attachments/assets/3411107d-1e84-47a3-88ca-4c2f1204a05b" />

### Next Project

Amazon ECS Service Auto Scaling

In the next project, I will extend this ECS Fargate architecture by implementing Service Auto Scaling based on CPU utilization. The goal is to automatically scale the number of running tasks in response to application demand while maintaining performance and optimizing costs.

### Planned Skills

* Amazon ECS Service Auto Scaling
* CloudWatch Metrics
* Target Tracking Scaling Policies
* Containerized Application Scaling
* Performance Monitoring
* Cost Optimization
