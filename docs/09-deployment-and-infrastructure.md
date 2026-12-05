# Chapter 9: Deployment, AWS Infrastructure and CI/CD

← Back to Main README

## 9.1 Introduction

Deploying LoveDigitals Importation Hub was an important part of the development process.

After building the frontend and backend locally, I needed to configure a production environment where customers could access the application online.

I used Amazon Web Services (AWS) to host the application, with separate EC2 instances for the frontend and backend.

This chapter documents the cloud infrastructure, server configuration, deployment process, domain configuration, CI/CD automation and operational tools used to run the application.

## 9.2 Cloud Infrastructure Technology Stack

The deployment environment uses the following technologies:

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud virtual servers |
| AWS VPC | Network environment |
| AWS Security Groups | Network access control |
| Ubuntu | Server operating system |
| Nginx | Web server and reverse proxy |
| Node.js | Backend runtime |
| React and Vite | Frontend application and production build |
| PM2 | Backend process management |
| MongoDB Atlas | Managed database |
| Certbot | SSL certificate management |
| Let's Encrypt | HTTPS certificates |
| Namecheap | Domain and DNS management |
| Git and GitHub | Version control and source code management |
| GitHub Actions | CI/CD automation |
| SSH | Secure remote server access |
| rsync | Frontend file synchronisation |
| MobaXterm | SSH access and server administration |

## 9.3 AWS Infrastructure Overview

I deployed the frontend and backend on separate AWS EC2 instances.

This separation allows each application component to run independently while communicating through the configured API endpoint.

The infrastructure was created in the AWS Stockholm region:

`eu-north-1`

### EC2 Instance Information

The production environment consists of two EC2 instances:

| Component | Responsibility |
|---|---|
| Frontend EC2 | Hosts the React application |
| Backend EC2 | Runs the Node.js and Express API |

The frontend instance serves the React application, while the backend instance runs the Node.js and Express API.

![lovedigitals AWS Deployment Architecture](Architecture.PNG)

*Figure 9.1: High-level architecture of Lovedigitals Importation Hub, showing the frontend and backend infrastructure, application services, database and external integrations.*

## 9.4 Virtual Private Cloud and Network Configuration

I configured an AWS Virtual Private Cloud to provide the network environment for the application servers.

The VPC provides the network boundary within which the EC2 resources operate.

![AWS VPC Configuration](VPC.jpg)

*Figure 9.2: AWS VPC configuration for the Lovedigitals production environment.*

### Security Groups

Security Groups were configured to control incoming and outgoing network traffic.

These rules are important because the production servers should only expose the network access required for their responsibilities.

![AWS Security Groups](Security.jpg)

*Figure 9.3: AWS Security Groups configured for the application infrastructure.*

### SSH Access

I used MobaXterm to connect to the Ubuntu instances through SSH.

This allowed me to:

- Access the production servers.
- Manage application files.
- Install and update packages.
- Configure server services.
- Build and deploy the frontend.
- Monitor and restart the backend.

SSH also supports automated deployment by allowing GitHub Actions workflows to connect securely to the production servers.

## 9.5 Frontend Deployment

The frontend is built with React and Vite.

Before deployment, I generated the production build locally using:

```bash
npm run build
```

This produces a `dist` directory containing the compiled frontend files.

The same production build command is also executed automatically by the frontend GitHub Actions workflow.

### Frontend Production Configuration

The frontend uses the production API URL:

```env
VITE_API_URL=https://api.lovedigitals.online
```

This ensures that the deployed application communicates with the production backend rather than the local development API.

### Frontend Server Directory

The production frontend files were deployed to the following server directories during deployment:

```text
/var/www/lovedigitals-frontend
```

and:

```text
/var/www/lovedigitals
```

![Frontend EC2 Server](Frontend.jpg)

*Figure 9.4: SSH terminal session on the frontend Ubuntu EC2 instance.*

### Nginx Configuration

Nginx serves the generated frontend files.

It also handles the configured HTTPS and frontend routing requirements.

![Nginx Service Status](Nginx.jpg)

*Figure 9.5: Nginx service status and configuration test on the production server.*

The production website is accessible at:

https://lovedigitals.online

## 9.6 Backend Deployment

The backend runs separately on its own AWS EC2 instance.

The production backend project directory is:

```text
~/lovedigitals-backend/lovedigitals-importation-hub/lovedigitals-importhub-backend
```

The application runs on the configured Node.js environment and uses port:

`5000`

![Backend EC2 Server](Backend.jpg)

*Figure 9.6: SSH session on the backend Ubuntu EC2 instance.*

### Environment Configuration

The backend uses environment variables for production configuration.

Important variables include:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PAYSTACK_SECRET_KEY=your_paystack_secret
```

Cloudinary configuration values are also maintained in the backend environment.

Sensitive credentials are not included in the frontend source code.

## 9.7 PM2 Process Management

I used PM2 to manage the Node.js backend process.

The production process is named:

`Lovedigitals-backend`

PM2 helps keep the backend running and provides commands for checking application status, viewing logs and restarting the process.

### PM2 Process Monitoring

![PM2 Backend Process Monitoring](PM2.jpg)

*Figure 9.7: PM2 process monitoring dashboard for the Lovedigitals backend application.*

### Useful PM2 Commands

Check running processes:

```bash
pm2 list
```

Check process status:

```bash
pm2 status
```

View backend logs:

```bash
pm2 logs Lovedigitals-backend
```

Restart the backend:

```bash
pm2 restart Lovedigitals-backend
```

Save the current process list:

```bash
pm2 save
```

These commands are useful when maintaining the backend after deployment.

The automated backend deployment workflow also executes a PM2 restart after updating the application code, allowing the running process to load the deployed changes.

## 9.8 Domain and DNS Configuration

The application domain is managed through Namecheap.

The production environment uses two main addresses:

| Component | Domain |
|---|---|
| Frontend | lovedigitals.online |
| Backend API | api.lovedigitals.online |

DNS configuration connects these domain names to their respective hosting environments.

This allows customers to access the website through the main domain while the frontend communicates with the backend through the API subdomain.

![Namecheap Advanced DNS Host Records](namecheap-advanced-dns-records.PNG)

*Figure 9.8: Namecheap Advanced DNS host records used in domain configuration and management.*

*Figure 9.8: Namecheap domain management dashboard used to manage the Lovedigitals website domain.*

## 9.9 HTTPS and SSL Configuration

I configured HTTPS for the production application using Certbot and Let's Encrypt.

HTTPS protects communication between the user's browser and the deployed application through encrypted connections.

Nginx works with the SSL configuration to serve the application securely.

![Let's Encrypt SSL Certificate](SSL.jpg)

*Figure 9.9: Certbot certificate information showing the SSL certificates configured for the frontend and backend domains.*

The production website is accessible through HTTPS:

https://lovedigitals.online

The backend API is also configured for HTTPS:

https://api.lovedigitals.online

## 9.10 MongoDB Atlas Connection

The production backend connects to MongoDB Atlas through the configured `MONGO_URI` environment variable.

This keeps the database separate from the application server.

The connection allows the backend to perform database operations for:

- Customer accounts.
- Products and categories.
- Shopping carts.
- Orders.
- Wallets.
- Transactions.
- Refunds.
- Notifications.
- Administrative records.

## 9.11 Production Environment Configuration

The application uses separate environment configurations for local development and production.

The frontend production configuration contains the deployed API URL.

The backend production configuration contains the database connection, authentication secret, payment credentials and Cloudinary configuration.

Keeping these values in environment variables makes it easier to manage configuration without placing sensitive credentials directly in application source files.

The GitHub Actions deployment workflows also use SSH-based access to coordinate production deployment operations.

## 9.12 Version Control and Automated CI/CD Deployment

Git and GitHub are used for source code version control and managing application updates.

Initially, application deployment involved manually connecting to the AWS EC2 instances and updating the application. To improve deployment efficiency and reduce repetitive manual server operations, I implemented automated deployment workflows using GitHub Actions.

The project uses two separate deployment workflows:

| Workflow | Responsibility |
|---|---|
| Deploy LoveDigitals Frontend | Builds and deploys the production frontend |
| Deploy LoveDigitals Backend | Updates the production backend and restarts its process |

Both workflows operate with the `main` branch.

### Frontend CI/CD Workflow

The frontend workflow automates the production build and deployment process.

The verified workflow stages include:

**1. Set up job**

GitHub Actions prepares the runner for the deployment process.

**2. Checkout repository**

The workflow retrieves the application source code using:

```yaml
actions/checkout@v4
```

**3. Setup Node.js**

The workflow configures the Node.js environment using:

```yaml
actions/setup-node@v4
```

The successful deployment logs show Node.js version `22.23.5` being used by the runner.

**4. Dependency caching and installation**

The workflow uses npm dependency caching to improve installation efficiency between workflow runs.

It then installs the frontend project dependencies.

**5. Build frontend**

The workflow executes:

```bash
npm run build
```

Vite generates the production-ready frontend files inside the `dist` directory.

The successful deployment logs show Vite version `8.0.10` and the transformation of 508 modules.

**6. Configure SSH**

The workflow prepares SSH access for deployment to the frontend EC2 server.

**7. Deploy frontend**

The workflow synchronises the generated frontend files with the production server.

The deployment logs show incremental file synchronisation, including the transfer of updated assets and removal of obsolete generated assets.

This updates the production frontend without requiring the build process to be performed manually on the EC2 instance.

### Frontend Workflow Summary

```text
GitHub Repository
        |
        v
GitHub Actions Runner
        |
        v
Checkout Repository
        |
        v
Setup Node.js
        |
        v
Restore npm Cache
        |
        v
Install Dependencies
        |
        v
Build Frontend
    npm run build
        |
        v
Generate dist/
        |
        v
Configure SSH
        |
        v
Synchronise Frontend Files
        |
        v
Frontend EC2 Server
```

### Backend CI/CD Workflow

The backend workflow automates the process of updating the production backend application.

The successful deployment logs confirm the following operations:

**1. Set up job**

GitHub Actions prepares the deployment runner.

**2. Configure SSH**

The workflow prepares SSH configuration and connects to the backend Ubuntu EC2 instance.

**3. Deploy backend**

The deployment process accesses the application repository on the server and retrieves updates from the GitHub `main` branch.

The successful deployment logs show the repository being updated through a Git fast-forward operation.

An example from the deployment output is:

```text
* branch main -> FETCH_HEAD

Updating 9197148..37eaa0d
Fast-forward
```

This confirms that the production server retrieves the latest committed application changes from the repository.

**4. Restart backend process**

After the application update, the workflow applies a PM2 restart to the backend process.

The deployment output confirms:

```text
[PM2] Applying action restartProcessId
on app [laurelite-backend]
```

The PM2 output confirms that the restart operation completed successfully.

This allows the running backend process to load the deployed application changes.

### Backend Workflow Summary

```text
GitHub Repository
        |
        v
GitHub Actions Runner
        |
        v
Configure SSH
        |
        v
Connect to Backend EC2
        |
        v
Fetch Latest Repository Changes
        |
        v
Git Fast-Forward Update
        |
        v
Restart Backend with PM2
        |
        v
Production Backend Running
```

### Workflow Execution and Deployment Verification

GitHub Actions provides a deployment history for both workflows.

Each workflow execution records information such as:

- Workflow name.
- Commit reference.
- Source branch.
- Execution status.
- Individual deployment steps.
- Execution duration.
- Deployment logs.

During the December 2026 redesign deployment, both frontend and backend workflows were successfully executed.

The frontend workflow handled the production redesign and a subsequent production API configuration update.

The backend workflow also completed successfully after resolving deployment directory issues.

These execution records demonstrate the successful use of automated deployment workflows to update the production application.

GitHub Actions also provides visibility into unsuccessful workflow runs, making it possible to inspect errors, correct deployment issues and execute the workflows again.

The implementation represents a significant improvement over the earlier manual deployment approach. Instead of relying entirely on manual server access for application updates, GitHub Actions now coordinates important deployment operations.

## 9.13 Production Monitoring

Datadog was used during the monitoring setup to configure infrastructure monitoring on the Ubuntu environment.

The monitoring setup included options for additional application performance monitoring and log collection.

![Datadog Agent Installation](Datadog.JPG)

*Figure 9.10: Datadog Agent installation and configuration screen for the Linux production environment.*

Slack and email alert integrations were also configured.

Monitoring provides operational visibility and helps identify potential application or server issues.

## 9.14 Production Verification

After deployment, the application was made accessible through its production domains.

The deployment process involved configuring the frontend, backend, database connection, domain, HTTPS and server processes.

The automated deployment workflows also provide execution logs and success or failure statuses that help verify individual deployment operations.

The payment and wallet workflows were also tested end-to-end in production, as documented in Chapter 8.

## 9.15 Deployment Architecture Summary

The production environment can be summarised as follows:

```text
                  INTERNET
                      |
                      v
             lovedigitals.online
                      |
                      v
               FRONTEND EC2
                 Ubuntu
                  Nginx
                      |
                      |
             API Requests over HTTPS
                      |
                      v
             api.lovedigitals.online
                      |
                      v
                BACKEND EC2
                  Ubuntu
              Node.js + Express
                    PM2
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       MongoDB     Paystack   Cloudinary
        Atlas      Payments   Media


              AUTOMATED DEPLOYMENT
                      |
                      v
               GitHub Repository
                      |
                      v
                GitHub Actions
                      |
             +--------+--------+
             |                 |
             v                 v
       Frontend Workflow  Backend Workflow
             |                 |
             v                 v
        Vite Build        SSH Deployment
             |                 |
             v                 v
       Frontend EC2       Backend EC2
             |                 |
             v                 v
     File Synchronisation  Git Update
                                |
                                v
                           PM2 Restart
```

The production environment combines AWS-hosted application infrastructure with GitHub Actions-based deployment automation.

The frontend and backend remain independently hosted and are updated through their respective deployment workflows.

## 9.16 Conclusion

Deploying LoveDigitals Importation Hub on AWS was an important milestone in the project.

I worked across cloud infrastructure, server configuration, frontend deployment, backend process management, domain configuration, HTTPS and production troubleshooting.

The implementation of GitHub Actions introduced automated deployment workflows for the frontend and backend.

This reduced dependence on repetitive manual deployment operations and provided a more consistent and traceable way to update the production application.

The experience strengthened my practical understanding of cloud infrastructure, Linux server administration, CI/CD automation, production deployment and DevOps.

---

← Previous: Payments and Wallet System | Back to Main README | Next: SEO and Maintenance →
