To deploy to ECS

# Prequisites
have aws account (root or IAM) with sufficient rights.

# Steps

### 1. Build image for a site
Each site will need an image. In your local, move to the project folder, checkout to master and be sure the folder is clean. After that execute below command

```shell
> sh bin/prod-build.sh \
    --root_url=https://www.example.com \
    --base_api_url=https://www.example.com \
    --base_ssr_api_url=http://api.tm3.local:7000 \
    --root_domain=www.example.com
```

where

| param | meaning |
| ------ | ------ |
| root_url | site url |
| base_api_url | url to request to api, domain should be the same as site domain | 
| base_api_url | this is fixed to `http://api.tm3.local:7000` | 
| base_api_url | site domain | 

an image with name `harbor.zinza.com.vn/rs-lab/toremasse3-client:DOMAIN-SLUG` is built and pushed to gitlab registry

for example with the above command, the output image is `harbor.zinza.com.vn/rs-lab/toremasse3-client:www-example-com`

### 2. Create ECS Task

1. Login into AWS console https://console.aws.amazon.com/console/home
2. Access ECS Dashboard > `Task Definitions`
3. Click `Create new Task Definition`, or choose an existing task (task with name `*client*` or sitename) and `Create new revision` to duplicate the task
4. If you are creating new task, choose `Fargate` as Launch type
5. Input the following

| input | value | note |
| ------ | ------ | ------ |
| Task Definition Name | `toremasse3-DOMAIN_SLUG` | abitrary name, following convention is recommended |
| Task Role | `ecsTaskExecutionRole` | fixed |
| Network Mode | `awsvpc` | fixed |
| Requires compatibilities | chose `Fargate` | |
| Task execution role | chose `ecsTaskExecutionRole` | fixed |
| Task memory (GB) | 1GB | memory size for container (maybe 0.5G is enough, but nuxt server is memory expensive) |
| Task CPU (vCPU)| 0.25 vCPU | using the smallest |

6. Create container using `Add container` with the below parameters

| input | value | note |
| ------ | ------ | ------ |
| Container name | `toremasse3-client` | abitrary name |
| Image | `harbor.zinza.com.vn/rs-lab/toremasse3-client:DOMAIN-SLUG` | get after building image |
| Private repository authentication | Yes | fixed |
| Secrets Manager ARN or name | Toremasse3ClientRegistrySecret | fixed |
| Port mappings  | 4000 | fixed |

Under `ENVIRONMENT` section, input environment variable

| key | value | note |
| ------ | ------ | ------ |
| BASE_API_URL | `https://SITE.DOMAIN` | same as site domain |
| BASE_SSR_API_URL | `http://api.tm3.local:7000` | http |
| ROOT_DOMAIN | SITE.DOMAIN | |
| ROOT_URL | `https://SITE.DOMAIN` | site url |
| SSR_PORT | 4000 | fixed |

Click `Create`/`Update` to complete the container definition

7. Click `Create` to create Task Definition

### 3. Create service
Create service to maintain the running status of container

1. Click `Clusters` on left sidebar
2. Choose cluster `toremasse3-prod`
3. In tab `Services`, click `Create`
4. Input below parameters

| input | value | note |
| ------ | ------ | ------ |
| Task Definition | `toremasse3-DOMAIN_SLUG` | choose the Task Definition created above, with revision latest or appropriate |
| Platform version | LATEST | fixed |
| Cluster | `toremasse3-prod` | fixed |
| Service name | `tm3-DOMAIN_SLUG` | abitrary, shoul follow convention |
| Number of tasks | 1 | fixed |

Click `Next`

| input | value | note |
| ------ | ------ | ------ |
| Cluster VPC | vpc-5921223e | fixed |
| Load balancing | Application Load Balancer | |
| Health check grace period | 600 | fixed, available after selecting ALB |
| Load balancer name | `toremasse3` | |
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

### 4. Setup Load Balancer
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

Be careful to verify the `Forward to` to the target grouop `ecs-tm3-DOMAIN` created in the above step
8. Update the Rules

### 5. Setup target group's health check
1. Go to EC2 dashboard, choose menu `Target Groups` on left sidebar
2. Choose the corresponding target group `ecs-tm3-DOMAIN`
3. In the below panel, switch to tab `Health checks`
4. Click `Edit health check`
5. In the `Port` section, choose `override`, input port number `4000`
6. Click `Save`

### 6. Create database
1. Insert data into these table in `toremasse_panel` in order: `agencies`, `companies`, `sites`, `dbinfos`
2. Create an empty database according to inserted `dbinfos`

`CREATE DATABASE `DB_NAME` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`

### 7. Verify the site

Check if the site is up and running.

