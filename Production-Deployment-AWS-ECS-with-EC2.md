To deploy to ECS with **EC2** Launch type

# Prequisites
have aws account (root or IAM) with sufficient rights.

# Steps

### 1. Build image for a api, cp-api, client site
The image will be build automatically when a feature branch are merged into master branch.

Note: All sites are using the same production image

To manually build production image, checkout your local project folder (api OR cp-api OR client) to master branch, move to the project root folder and then execute the following command

```shell
$ sh bin/prod-build.sh
```

An image with name following name is built and pushed to AWS registry ECR

| app | image |
| ------ | ------ |
| cp-api | 256295095336.dkr.ecr.ap-northeast-1.amazonaws.com/toremasse3/cp-api:master |
| api | 256295095336.dkr.ecr.ap-northeast-1.amazonaws.com/toremasse3/api:master | 
| client | 256295095336.dkr.ecr.ap-northeast-1.amazonaws.com/toremasse3/client:master | 

### 2. Create ECS Task

1. Login into AWS console https://console.aws.amazon.com/console/home
2. Access ECS Dashboard > `Task Definitions`
3. Click `Create new Task Definition`, or choose an existing task and `Create new revision` to duplicate the task
4. If you are creating new task, choose `EC2` as Launch type
5. Input the following

| input | value (example) | note |
| ------ | ------ | ------ |
| Task Definition Name | `tm3-cp-api` | abitrary name, following convention is recommended |
| Task Role | `ecsTaskExecutionRole` | fixed |
| Network Mode | `Bridge` | fixed |
| Requires compatibilities | chose `EC2` | |
| Task execution role | chose `ecsTaskExecutionRole` | fixed |
| Task memory (GB) | empty | it is important to leave this input empty |
| Task CPU (vCPU)| empty | it is important to leave this input empty |

6. Create container using `Add container` with the below parameters

| input | value (example) | note |
| ------ | ------ | ------ |
| Container name | `tm3-cp-api` | abitrary name |
| Image | `harbor.zinza.com.vn/rs-lab/toremasse3-cp-api:master` | get after building image |
| Private repository authentication | Yes | choose No if using ECR |
| Secrets Manager ARN or name | Toremasse3ClientRegistrySecret | no need to input if ECR |
| Memory Limits (MiB)* | Soft limit: 300 | it is important to input soft limit only. For cp-api and client, 200MB is ok. For api, maybe 300MB is needed |
| Port mappings  | Host: 0; Container: 4000 | fixed, container port for client is 4000, for api and cp-api is 7000 |

Under `ENVIRONMENT` section, input environment variables, depending on each app

Note: you need to create aws cloudwatch log group before you assign it to task definition. Otherwise, task will be failed when starting

Click `Create`/`Update` to complete the container definition

7. Click `Create` to create Task Definition

### 3. Create and setup cluster if not exist (briefing)

1. Create cluster with option `EC2 Linux + Networking`
- Create as empty cluster
2. In EC2 Dashboard, create Launch Configuration
- IAM Instance Profile: AmazonSSMRoleForInstancesQuickSetup
- Setup Security Group with opening port for HTTP, HTTPS, SSH, and custom TCP with port 0-65535 but limit access from load balancer only
- Setup User Data

```shell
#!/bin/bash
echo ECS_CLUSTER=tm3-ec2-prod >> /etc/ecs/ecs.config;echo ECS_BACKEND_HOST= >> /etc/ecs/ecs.config;
```

2 templates for Launch Configuration have been created, each with separated security group for controlling accesses
- tm3-ecs-prod-recruit-template
- tm3-ecs-prod-cp-template

3. In EC2 Dashboard, create Auto Scaling Group
- for each Launch Configuration above, create a ASG
- choose vpc-5921223e with all 3 subnets
- do not choose Instance protection with scale-in protected
- 2 ASG have been created
  - ASG-tm3-ecs-prod-recruit
  - ASG-tm3-ecs-prod-cp

4. In the above newly created cluster, create capacity provider that uses the ASG created in step 3
- Managed scaling: enabled
- Target capacity %: 100
- Managed termination protection: disabled

5. Setup default capacity provider for cluster (optional)

### 4. Create service
Create service to maintain the running status of container

1. Click `Clusters` on left sidebar
2. Choose cluster `tm3-ec2-prod`
3. In tab `Services`, click `Create`
4. Input below parameters

| input | value (example) | note |
| ------ | ------ | ------ |
| Capacity provider strategy | `Cluster default strategy` | for api and client service: CAPACITY_FOR_RECRUIT, for cp-api and cp-client: CAPACITY_FOR_CP |
| Task Definition | `tm3-cp-api` |choose the appropriate Task Definition created above, with revision latest or appropriate |
| Cluster | `toremasse3-prod` | fixed |
| Service name | `tm3-cp-api` | abitrary, shoul follow convention |
| Number of tasks | 1 | fixed |
| Deployment type | `Rolling update` | fixed |
| Placement Templates | `Binpack` | fixed |

Click `Next`

| input | value | note |
| ------ | ------ | ------ |
| Load balancing | Application Load Balancer | |
| Health check grace period | 30 | fixed, available after selecting ALB |
| Service IAM role | `AWSServiceRoleForECS` | |
| Load balancer name | `toremasse3` | fixed for production |
| Container | choose the container defined in task, click `Add to load balancer` | |
| Production listener port | `443: HTTPS` | |
| Target group name | `create new`, `ecs-tm3-DOMAIN`  | target group name is abitrary, but should follow convention |
| Target group protocol | HTTP | |
| Path pattern | anything, will be changed later | |
| Evaluation order | any number, can be changed later | |
| Health check path | `/` | fixed |
| Enable service discovery integration | unchecked | no need this function |

Click `Next`

| input | value | note |
| ------ | ------ | ------ |
| Service Auto Scaling | Do not adjust the service’s desired count | |

Click `Next`, review the setting and click `Create Service`

### 5. Setup Load Balancer
1. Go to EC2 dashboard, choose menu `Load Balacers` on left sidebar
2. Choose load balancer `toremasse3`
3. In the below panel, switch to tab `Listeners`
4. Click `View/edit rules` on listener HTTPS
5. Find the new rule created in the above step (with the corresponding path pattern)
6. Change to edit mode (click on button in the toolbar above)
7. Edit the rule to change the condition to

| condition | value | note |
| ------ | ------ | ------ |
| Header host | DOMAIN.NAME | |

Be careful to verify the `Forward to` to the target group `ecs-tm3-DOMAIN` created in the above step
8. Update the Rules

### 6. Create database
1. Insert data into these table in `toremasse_panel` in order: `agencies`, `companies`, `sites`, `dbinfos`
2. Create an empty database according to inserted `dbinfos`

`CREATE DATABASE `DB_NAME` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`

### 7. Verify the site

Check if the site is up and running.

### 8. Note
- api, client, cp-api, cp-client will need public domains
- in each task's container's environment variables, use the public domain to setup connection between services
- the following resources are created and should be fixed

| Type | Name | note |
| ------ | ------ | ------ |
| ECS Cluster | tm3-ec2-prod | |
| Launch Configuration | tm3-ecs-prod-recruit-template | this is template only, we should make a new one with appropriate instance type |
| Launch Configuration | tm3-ecs-prod-cp-template | this is template only, we should make a new one with appropriate instance type |
| Auto Scaling Group | ASG-tm3-ecs-prod-recruit | fixed |
| Auto Scaling Group | ASG-tm3-ecs-prod-cp | fixed |
| Load Balancer | toremasse3 | |
| Security Group | toremasse3-prod | fixed, security group to attach to load balancer toremasse3 |
| Security Group | tm3-ecs-prod-recruit | fixed, security group to attach to instances of api and client services |
| Security Group | tm3-ecs-prod-cp | fixed, security group to attach to instances of cp-api and cp-client services, and access restriction should be setup here |
| Capacity provider | CAPACITY_FOR_RECRUIT | fixed, capacity provider in cluster `tm3-ec2-prod` using ASG-tm3-ecs-prod-recruit |
| Capacity provider | CAPACITY_FOR_CP | fixed, capacity provider in cluster `tm3-ec2-prod` using ASG-tm3-ecs-prod-cp |
