# Deploying a Node.js Web App on AWS Elastic Beanstalk

Hands-on lab: package a small Node.js app, deploy it to **AWS Elastic Beanstalk** from the AWS Console, verify it through the public URL, then terminate everything to avoid cost.

| | |
|---|---|
| **Cloud / Region** | AWS, US West (Oregon) `us-west-2` |
| **Service** | AWS Elastic Beanstalk (Web server environment) |
| **Application / Environment** | `Adel-app` / `Adel-app-env` |
| **Platform** | Node.js 24 on 64-bit Amazon Linux 2023 (platform version 6.11.9) |
| **Environment type** | Single instance (`t3.micro`, x86_64, On-Demand) |
| **App version label** | `V1.0` |
| **Date run** | October 5, 2026 |
| **Result** | Environment launched, health **Green**, app reachable on a public URL, then terminated |

---

## 1. What this project demonstrates

- Deploying an application to AWS **without manually building servers**: Beanstalk creates and wires the EC2 instance, security group, Elastic IP, Auto Scaling group, and S3 bucket for you.
- Choosing a **platform** (Node.js 24 / Amazon Linux 2023) and uploading a **zipped source bundle** as the first application version.
- Using IAM correctly with Beanstalk: a **service role** (for Beanstalk itself) and an **EC2 instance profile** (for the instances).
- Reading Beanstalk **events** to follow and troubleshoot a deployment.
- Cleaning up resources after the lab.

## 2. Architecture

```mermaid
flowchart LR
    U[User browser] -->|HTTP :80| EIP[Elastic IP]
    subgraph Beanstalk["Elastic Beanstalk environment: Adel-app-env (us-west-2)"]
        EIP --> EC2[EC2 t3.micro<br/>Node.js 24 app]
        ASG[Auto Scaling group<br/>managed by Beanstalk] -.manages.-> EC2
        SG[Security group] -.protects.-> EC2
    end
    S3[(S3 bucket<br/>app versions + env data)] -.source bundle.-> EC2
```

A **single-instance** environment has one EC2 instance with an Elastic IP and no load balancer. It is cheap and simple, good for learning and dev/test. (See section 8 for the load-balanced variant.)

## 3. The application

A small Node.js / Express app packaged as a `.zip`:

```
beanstalk-app.zip
├── package.json
├── server.js
└── public/
    └── index.html
```

When opened in a browser the page shows live details from the instance that served the request:

- Instance ID, Availability Zone, instance type
- Node.js version and environment (`production`)
- Server uptime and number of API requests served
- A **"Ping the server"** button that calls the API and shows which host answered and the response time

> The source code is not stored in this folder, only the documentation and screenshots. Add the app folder here if you want the repo to be fully reproducible.

## 4. Deployment steps (AWS Console)

**Step 1: Create the application and environment**
Elastic Beanstalk, **Create environment**, choose **Web server environment**.

- Application name: `adel-app`
- Environment name: `Adel-app-env`
- Domain prefix: `adel-app` (gives `adel-app.us-west-2.elasticbeanstalk.com`)
- Platform: **Node.js**, branch **Node.js 24 running on 64bit Amazon Linux 2023**, version **6.11.9 (Recommended)**

![Create environment](Screenshot/1.PNG)

**Step 2: Upload the code**
Choose **Upload your code**, set version label `V1.0`, and upload the zipped app.

**Step 3: Service access (IAM)**

- Service role: default `aws-elasticbeanstalk-service-role`
- EC2 instance profile: custom role `Adel-aws-elasticbeanstalk-ec2-role`
- EC2 key pair: `adel-ke` (SSH access if needed)

![Service access](Screenshot/2.PNG)

**Step 4: Infrastructure and scaling**

- Environment tier: **Web server environment**
- Environment type: **Single instance**
- Fleet composition: **On-Demand**
- Architecture: **x86_64**, instance type **t3.micro**

![Tier and scaling](Screenshot/3.PNG)

**Step 5: Monitoring and logging**

- Health reporting: **Basic**, interval **5 minutes**
- CloudWatch log streaming: **not enabled**
- Email notifications: none

![Monitoring and updates](Screenshot/5.PNG)

**Step 6: Review and submit.** Beanstalk starts creating the environment.

## 5. Results

### Environment launched, Green

Beanstalk reports **"Environment successfully launched"**, health **Green**, running version **V1.0**, platform state **Supported**.

![Environment launched](Screenshot/6-%20success.PNG)

### Events timeline (Oct 5, 2026, UTC+3)

| Time | Event |
|---|---|
| 14:27:00 | `createEnvironment` is starting |
| 14:27:01 | Uses the S3 bucket `elasticbeanstalk-us-west-2-<account-id>` for environment data |
| 14:27:43 | Security group and Elastic IP created |
| 14:28:33 | Waiting for EC2 instance to launch |
| 14:28:51 | **WARN**: default Node.js version of the platform was used instead of the version in `package.json` |
| 14:28:58 | Instance added to the Auto Scaling group |
| 14:29:01 | Instance deployment completed successfully |
| 14:29:08 | Environment health set to **GREEN** |
| 14:29:15 | Environment launched, app available at `adel-app.us-west-2.elasticbeanstalk.com` |

The whole launch took about **2 minutes 15 seconds**.

![Events](Screenshot/9.PNG)

### EC2 instance created by Beanstalk

One `t3.micro` instance in `us-west-2b`, state **Running**, **3/3 status checks passed**, with an Elastic IP attached.

![EC2 instance](Screenshot/10.PNG)

### Application verified in the browser

Opening `http://adel-app.us-west-2.elasticbeanstalk.com` shows the app with **"Server is healthy"**, Node.js **v24.21.0**, instance type **t3.micro**, AZ **us-west-2b**.

![App running](Screenshot/7.PNG)

Clicking **Ping the server** increments the request counter and shows which host answered and the latency.

![Ping the server](Screenshot/8.PNG)

## 6. Troubleshooting notes

**A. First launch attempt failed.**
The first environment launch failed because the instances could not communicate with Elastic Beanstalk. Screenshot 4 shows that attempt's network settings: a custom VPC with **private subnets** (`10.1.128.0/20`, `10.1.144.0/20`) and a custom security group. Instances in private subnets need a route to the internet (NAT gateway) or VPC endpoints to reach the Beanstalk service, and a single-instance environment relies on a public Elastic IP. The successful run's instance has a private IP in the `172.31.0.0/16` range (visible in screenshot 8), which is the default VPC range, so the fix was using the **default VPC with public subnets**.

![Failed attempt network settings](Screenshot/4.PNG)

**B. Warning about the Node.js version.**
The WARN event means Beanstalk ignored the Node version declared in `package.json` and used the platform's default. It did not break the deployment. To control this, either rely on the platform version (Node.js 24 here) or follow the Node.js platform docs for pinning the version.

**C. General checklist when an environment fails or goes Red:**

1. **Events** tab: read the first ERROR event.
2. **Logs** tab: request the last 100 lines or the full logs.
3. Confirm the **instance profile** (EC2 role) exists and has the Beanstalk managed policies.
4. Confirm networking: subnets, route to an internet gateway, security group allows inbound HTTP (port 80).
5. Confirm `package.json` has a valid `start` script (or the app has a `server.js`) and listens on the port Beanstalk provides.

## 7. Cleanup

To avoid charges the environment was terminated from **Actions, Terminate environment**. Events confirm the instance, security group, Elastic IP, and SNS topic were deleted and `terminateEnvironment completed successfully` (about 9 minutes after launch).

![Environment terminated](Screenshot/11.PNG)

> Also remember: the **S3 bucket** Beanstalk created for application versions and the **application itself** (`Adel-app`) are not deleted by terminating the environment. Delete them separately if you do not want to keep them.

## 8. Scaling variant (reference)

The Word file `Beanstalk-steps.docx` in this folder describes a **load-balanced** setup instead of a single instance. It is kept here as a reference for the "scalable" version of this lab:

| Setting | Value in that document |
|---|---|
| Environment type | Load balanced |
| Capacity | Min 2, Max 4 EC2 instances across 2 Availability Zones (`us-west-2a`, `us-west-2b`) |
| Scaling trigger | Scale out above 70% average CPU, scale in below 40% |
| Load balancer | Public Application Load Balancer, HTTP listener on port 80 |
| Health | Green / OK after provisioning |

Note that its environment name (`Test-env`), URL, and instance IDs differ from the screenshots in this folder, so treat it as a separate configuration and not as the run documented above.

## 9. Key concepts learned

| Concept | Meaning |
|---|---|
| **Application** | A logical container for versions and environments |
| **Application version** | A labeled, deployable bundle of code (`V1.0`) stored in S3 |
| **Environment** | The running set of AWS resources for one application version |
| **Web server tier** | Handles HTTP requests (vs. Worker tier for background jobs) |
| **Service role** | Lets Beanstalk manage AWS resources on your behalf |
| **EC2 instance profile** | Permissions your instances use (logs, S3, etc.) |
| **Single instance vs. load balanced** | One EC2 + Elastic IP vs. ALB + Auto Scaling for high availability |
| **Events / Health** | Where deployment progress and problems are reported |

## 10. Repository contents

```
AWS/Beanstalk/
├── README.md              ← this file
├── Beanstalk-steps.docx   ← original Word documentation
└── Screenshot/            ← console and browser screenshots (1 to 11)
```

## 11. Possible next steps

- Switch to a **load-balanced** environment (min 2, max 4) and watch the "Ping the server" button alternate between instances.
- Add a `.platform` / `.ebextensions` config or a `Procfile` to control how the app starts.
- Automate the deployment with the **EB CLI** (`eb init`, `eb create`, `eb deploy`) or a CI/CD pipeline.
- Rebuild the same environment with **Infrastructure as Code** (CloudFormation or Terraform).
- Enable **CloudWatch log streaming** and **Enhanced** health reporting.
