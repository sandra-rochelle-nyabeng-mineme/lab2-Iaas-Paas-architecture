# Lab 2 - IaaS/PaaS architecture

## 1- Deployment in the cloud using IaaS infrastructure

```mermaid
flowchart TD
    %% Étape 1 : VNet
    subgraph Step1 [Step 1 : VNet Creation]
        VNet[VNet - Virtual Network]
    end

    %% Étape 2 : VM
    subgraph Step2 [Step 2 :  VM creation ]
        VM1[VM1 - Backend Flask]
        VM2[VM2 - Frontend React]
        VM3[VM3 - Database Postgres]
        
    end

    %% Étape 3 : NSG
    subgraph Step3 [Step 3 :  NSG Configuration]
        NSG1[NSG - Backend Rules]
        NSG2[NSG - Frontend Rules]
        NSG3[NSG - Database Rules]
      
    end

    %% Étape 4 : Backend
    subgraph Step4 [Step 4 : Backend Flask deployment]

        Flask[install dependencies]
    end

    %% Étape 5 : Frontend
    subgraph Step5 [Step 5 : Frontend React deployment]


        React[React UI]
        
    end

    %% Étape 6 : Sécurisation & Monitoring 


    subgraph Step6 ["   Step 6 : Securing & Monitoring  "]

        SEC[Securing - TLS, Firewall]
        MON[Monitoring - Logs, Metrics, Alerts]
        
    end

    %% Séquence globale (ordre vertical)
    Step1 --> Step2 --> Step3 --> Step4 --> Step5 --> Step6

```
### Description 
To deploy our application on an IaaS infrastructure, we must provision and configure the cloud infrastructure. The first step is to create the virtual Network, deploy the virtual machines and configure the Network Security group. Next, we deploy all the services. 

At first, the database : install Postgres on the virtual machine, configure it and start the service.

Secondly deploy the backend, install dependencies and configure environment variables to launch the service.

Thirdly deploy the the frontend installing Node.js, clone and build the application.

When all the services are deployed, we can launch the reverse proxy to secure the backend with https, generate an SSL certificate, add monitoring tools and set up regular backups for the database. 

In summary, we deploy all the virtual machines and install all the dependencies, services and taking full responsability for the operating system, security, updates, scaling and more.

## 2- Deployment in the cloud using PaaS infrastructure
```mermaid
flowchart TD
    %% Main deployment steps
    Step1["Step 1: Provision PaaS Services"] --> Step2["Step 2: Deploy Database"]
    Step2 --> Step3["Step 3: Deploy Backend (Flask API)"]
    Step3 --> Step4["Step 4: Deploy Frontend (React UI)"]
    Step4 --> Step5["Step 5: Securing & Monitoring"]



    %% Styling
    classDef step fill:#f2f2f2,stroke:#333,stroke-width:2px,font-size:14px,padding:15px;
    class Step1,Step2,Step3,Step4,Step5 step;


```

### Description 
To deploy  our application on a PaaS infrastructure, we rely on the managed services provided by the cloud platform. The first step is to provision the required services, such as the managed database, the backend app service and the frontent app service.
Next, we deploy the application components:
First the database: we create a managed ProstgreSQL instance and configure access permissions.
Then the backend: we deploy the Flask API to the managed app service and configure environment variables.
and finally the frontend: we deploy the React application to the managed frontend service or static hosting, ensuring it connects to the backend API.

After deployment, we configure security and monitoring: enable HTTPS provided by the platform, configure firewall rules, enable logging and metrics and set up automated backups for the database.

In summary, deploying on a PaaS infrastructure allows us to focus on the application code while the platform manages the operating system, runtime environment, security, updates and scaling automatically.