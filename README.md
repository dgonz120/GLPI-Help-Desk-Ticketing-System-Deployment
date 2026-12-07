# GLPI Help Desk & Ticketing System Deployment

## Project Overview

This project demonstrates the deployment and configuration of a functional IT help desk and ticketing system using GLPI in a virtual lab environment.

GLPI was deployed on Kali Linux using Docker Compose, with MariaDB configured as the database backend. The project covers Docker installation, container configuration, GLPI deployment, administrative setup, user and group management, ticket creation, incident troubleshooting, knowledge base documentation, and database backup procedures.

The help desk environment was configured to simulate a small organization's IT support department. Several realistic support scenarios were created to demonstrate ticket management, categorization, prioritization, investigation, resolution documentation, and knowledge sharing.

## Lab Objectives & Tools

- **Objectives:** Install Docker, deploy GLPI, configure the database, establish a help desk environment, manage support tickets, document troubleshooting procedures, and perform a database backup.
- **Tools & Environment:** Kali Linux, Docker, Docker Compose, GLPI, MariaDB, Oracle VirtualBox, and a web browser.

| Machine / Tool | Purpose | IP Address / Access |
|---|---|---|
| Kali Linux | Host operating system | `10.0.2.15` |
| Docker Engine | Container management | Local |
| Docker Compose | Multi-container deployment | Version 2.40.3 |
| GLPI | IT service management and ticketing | `192.168.56.103:8080` |
| MariaDB | GLPI database backend | Internal Docker network |
| VirtualBox | Virtual lab environment | Host-only network |

The lab was conducted on Kali Linux using a VirtualBox network configuration. The host-only network interface was assigned `192.168.56.103`, allowing access to the GLPI web interface from the host system.

---

## Part 1 – Docker Installation & Environment Setup

### 1. Identify Network Interfaces

The network interfaces were inspected to identify the IP addresses assigned to the Kali Linux virtual machine.

```bash
ip addr
```

The system used two network interfaces:

- **eth0:** NAT interface assigned `10.0.2.15`.
- **eth1:** Host-only interface assigned `192.168.56.103`.

The host-only interface was used to access the GLPI web application from the host machine.

**Network Interface Configuration**

<img width="975" height="768" alt="image" src="https://github.com/user-attachments/assets/4a2c6e21-db94-45bd-a377-7b067f61db70" />

---

### 2. Update Package Lists

The Kali Linux package index was updated before installing Docker and its dependencies.

```bash
sudo apt update
```

This ensured that the package manager had access to the latest available package information.

**Package List Update**

<img width="975" height="547" alt="image" src="https://github.com/user-attachments/assets/4a7f7099-d304-4f3b-87bb-75d5126e30e2" />

---

### 3. Install Docker Engine

Docker Engine was installed using the Kali Linux package manager.

```bash
sudo apt install docker.io -y
```

The installation included Docker Engine and its required dependencies.

**Docker Engine Installation**

<img width="975" height="679" alt="image" src="https://github.com/user-attachments/assets/71f84ae4-8f95-4a84-a624-38f582c56ae5" />

---

### 4. Enable and Start Docker

The Docker service was enabled to start automatically and started immediately.

```bash
sudo systemctl enable --now docker
```

The Docker version was checked to verify that the installation completed successfully.

```bash
docker --version
```

**Docker Service and Version Verification**

<img width="969" height="230" alt="image" src="https://github.com/user-attachments/assets/aaa830b0-52e2-4c8d-a9f9-b4f062f942ea" />

---

### 5. Install Docker Compose

Docker Compose was installed separately to manage the GLPI and MariaDB containers.

```bash
sudo apt install docker-compose
```

The installed version was verified.

```bash
docker-compose --version
```

**Docker Compose Installation**

<img width="975" height="576" alt="image" src="https://github.com/user-attachments/assets/151bb25c-35ee-4d63-bf3d-18c2f74627e3" />

---

### 6. Verify Docker Installation

A test container was executed to verify that Docker could communicate with its daemon, download an image, and run a container.

```bash
sudo docker run hello-world
```

The successful output confirmed that Docker was operational.

The current Docker containers were also inspected.

```bash
docker ps
```

**Docker Installation Test**

<img width="975" height="615" alt="image" src="https://github.com/user-attachments/assets/26a76b24-219f-49a1-85fe-19fa8ac3431c" />


**Docker Container Verification**

<img width="970" height="108" alt="image" src="https://github.com/user-attachments/assets/b7015d0f-4438-41ac-9c96-e3383a279f06" />


---

### 7. Configure Docker User Permissions

The current user was added to the Docker group to allow Docker commands to be executed without repeatedly using `sudo`.

```bash
sudo usermod -aG docker $USER
```

The user must log out and back in, or start a new session, for the group membership change to take effect.

**Docker Group Configuration**

<img width="975" height="75" alt="image" src="https://github.com/user-attachments/assets/824864da-477f-4c14-9f82-b15e8bb53dee" />


---

### 8. Create the Project Directory

A dedicated directory was created to store the Docker Compose configuration and environment variables.

```bash
mkdir -p ~/helpdesk-lab
cd ~/helpdesk-lab
```

The current working directory was verified.

```bash
pwd
```

**Help Desk Project Directory**

<img width="961" height="89" alt="image" src="https://github.com/user-attachments/assets/3f94cace-d00b-4c9f-89c9-1afa29038ff8" />
<img width="975" height="101" alt="image" src="https://github.com/user-attachments/assets/f9a2e695-e2d9-43c0-b474-c29f255af566" />


---

## Part 2 – GLPI Deployment & Database Configuration

### 1. Create the Environment Configuration File

An `.env` file was created to store the environment variables required by the GLPI and MariaDB containers.

```bash
nano .env
```

The configuration included the following variables:

```ini
GLPI_DB_HOST=db
GLPI_DB_NAME=glpi
GLPI_DB_USER=glpi
GLPI_DB_PASSWORD=YOUR_SECURE_PASSWORD

MYSQL_ROOT_PASSWORD=YOUR_SECURE_ROOT_PASSWORD
```

These variables define the database hostname, database name, database user, and authentication credentials.

The database hostname was set to `db`, corresponding to the MariaDB service name in the Docker Compose configuration.

**Environment Variables Configuration**

<img width="975" height="78" alt="image" src="https://github.com/user-attachments/assets/a0bf461d-778c-4d27-97f4-4a7bfce3ec53" />
<img width="975" height="244" alt="image" src="https://github.com/user-attachments/assets/f54f72a4-3a6e-45f0-832a-fd74058cbe9c" />

**Security Note:** The actual `.env` file must not be uploaded to GitHub. A sanitized `.env.example` file should be included instead.

---

### 2. Create the Docker Compose Configuration

A `docker-compose.yml` file was created to define the two services required by the lab:

- **db:** MariaDB database container.
- **glpi:** GLPI application container.

```bash
nano docker-compose.yml
```

The configuration defined the container images, environment variables, persistent storage, network communication, and application port mapping.

```yaml
services:
  db:
    image: mariadb:10.11
    container_name: helpdesk-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${GLPI_DB_NAME}
      MYSQL_USER: ${GLPI_DB_USER}
      MYSQL_PASSWORD: ${GLPI_DB_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql

  glpi:
    image: glpi/glpi:latest
    container_name: helpdesk-glpi
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "8080:80"
    volumes:
      - glpi_data:/var/glpi
    depends_on:
      - db

volumes:
  db_data:
  glpi_data:
```

Docker Compose was used to define the application and database as separate services.

Persistent Docker volumes were configured to retain database and GLPI application data when containers were stopped or recreated.

Port `8080` on the Kali Linux virtual machine was mapped to port `80` inside the GLPI container.

**Docker Compose Configuration**

<img width="975" height="84" alt="image" src="https://github.com/user-attachments/assets/54555236-3e12-4c89-a448-845900565771" />
<img width="975" height="759" alt="image" src="https://github.com/user-attachments/assets/e0440165-1d15-4705-8986-21bf5c271edf" />


---

### 3. Verify Project Configuration Files

The project directory was inspected to confirm that the configuration files had been created.

```bash
cd ~/helpdesk-lab
ls -la
```

The directory contained:

- `docker-compose.yml`
- `.env`

**Project File Verification**

<img width="975" height="198" alt="image" src="https://github.com/user-attachments/assets/4415c93d-2636-4949-bceb-b26f29c0b8eb" />


---

### 4. Deploy the GLPI and MariaDB Containers

Docker Compose was used to download the required images and deploy both services.

```bash
docker-compose up -d
```

The `-d` option runs the containers in detached mode, allowing them to operate in the background.

The deployment process downloaded the GLPI and MariaDB images and initialized the containers.

**Docker Compose Deployment**

<img width="975" height="1013" alt="image" src="https://github.com/user-attachments/assets/7f0551f1-74d2-4a43-9c92-e0d6250cddaa" />


---

### 5. Verify Container Status

The running containers were inspected to confirm that both services had started.

```bash
docker ps
```

The expected containers were:

| Container | Image | Purpose |
|---|---|---|
| `helpdesk-glpi` | `glpi/glpi:latest` | GLPI application |
| `helpdesk-db` | `mariadb:10.11` | Database backend |

The GLPI container was configured to expose port `8080` on the host, while MariaDB remained accessible through the internal Docker network.

**Running Docker Containers**

<img width="975" height="232" alt="image" src="https://github.com/user-attachments/assets/98f98711-7eb6-47ee-ab51-6d1996864c67" />


---

### 6. Monitor GLPI Initialization

The GLPI container logs were inspected to monitor application initialization and database connectivity.

```bash
docker-compose logs -f glpi
```

The logs showed the creation of required GLPI directories, database readiness checks, and the automatic installation process.

The application waited until the MariaDB service became available before proceeding.

**GLPI Container Initialization**

<img width="975" height="1074" alt="image" src="https://github.com/user-attachments/assets/b308d8d9-7cc4-4e6f-a61e-5b9c50bf6e1b" />


---

### 7. Inspect MariaDB Initialization

The MariaDB container logs were reviewed to verify that the database service initialized successfully.

```bash
docker-compose logs db
```

The output displayed database initialization, InnoDB startup, and MariaDB server activity.

Some system-level warnings appeared during initialization, but the database files were initialized and the service proceeded with startup.

**MariaDB Database Initialization**

<img width="975" height="1052" alt="image" src="https://github.com/user-attachments/assets/91a051fd-19cb-49a4-b5e8-c41d3b92b0d5" />


---

## Part 3 – GLPI Web Interface & Administrative Configuration

### 1. Access the GLPI Web Interface

Once the containers were running and the application initialization completed, the GLPI web interface was accessed through a browser.

```text
http://192.168.56.103:8080
```

The GLPI authentication page confirmed that the web application was accessible through the host-only network.

**GLPI Authentication Page**

<img width="975" height="662" alt="image" src="https://github.com/user-attachments/assets/4923db49-7adf-4379-b400-679b47151999" />


---

### 2. Access the GLPI Dashboard

After authentication, the GLPI dashboard was accessed to review the administrative interface.

The dashboard provided an overview of the help desk environment, including:

- Computer and device inventory.
- User and group information.
- Ticket statistics.
- Administrative options.
- Application management tools.

The dashboard served as the central interface for managing the simulated IT support environment.

**GLPI Administrative Dashboard**

<img width="975" height="654" alt="image" src="https://github.com/user-attachments/assets/6dd8a567-0a2e-4064-99a8-8deb8ef9d1a1" />


---

### 3. Review User Accounts

The user management section was accessed through:

**Administration → Users**

Several accounts were available in the environment, including the administrative account and simulated employee accounts.

These accounts represented different users who could submit IT support requests.

**GLPI User Management**

<img width="975" height="598" alt="image" src="https://github.com/user-attachments/assets/fc183e17-f007-48fa-8b4d-fd7542178582" />


---

### 4. Configure Organizational Groups

Groups were reviewed and configured to represent different organizational departments and support functions.

The following groups were included:

| Group | Purpose |
|---|---|
| IT Support | Technical support personnel |
| Human Resources | HR employees |
| Finance | Finance employees |
| Operations | Operations employees |

Groups provide a way to organize users and support responsibilities within the GLPI environment.

**Organizational Group Configuration**

<img width="975" height="361" alt="image" src="https://github.com/user-attachments/assets/4b222863-d14a-4dbe-aa48-24c6e7584d7c" />


---

### 5. Configure ITIL Categories

ITIL categories were configured to organize incoming support requests based on the type of issue.

The following categories were created:

| Category | Example Support Request |
|---|---|
| Hardware | Computer performance problems |
| Software | Application-related issues |
| Network | Connectivity problems |
| Account & Access | Login and password issues |
| Email | Email-related incidents |
| Security | Suspicious emails and security concerns |
| Printers | Printing and peripheral problems |

These categories helped organize tickets and provided a consistent classification system for the simulated help desk.

**ITIL Category Configuration**

<img width="975" height="373" alt="image" src="https://github.com/user-attachments/assets/bcc52699-e796-4706-bbe7-659e97da795c" />


---

## Part 4 – Help Desk Operations & Ticket Management

### 1. Create Support Tickets

The GLPI Assistance section was used to create and manage simulated IT support requests.

Each ticket represented a realistic issue that an employee might report to an organization's IT department.

The ticket configuration included:

- Ticket title and description.
- Requesting user.
- Assigned technician.
- Ticket type.
- ITIL category.
- Urgency.
- Impact.
- Priority.
- Status.
- Resolution documentation.

The scenarios were intentionally selected to be simple enough to reproduce in a virtual lab while demonstrating common IT support responsibilities.

**Creating Support Tickets**

<img width="975" height="602" alt="image" src="https://github.com/user-attachments/assets/e4179bef-a518-4972-b583-ed9970c5381e" />


---

### 2. Ticket #001 – Windows Login Issue

**Category:** Account & Access  
**Type:** Incident  
**Priority:** High

**Title:** Unable to Log Into Windows

**Reported Issue:**

The employee reported being unable to authenticate to their Windows workstation. The password was being rejected, preventing access to the account.

**Investigation:**

The account status and authentication issues were reviewed. The simulated troubleshooting process focused on account access and password verification.

**Resolution:**

Account access was restored by following the authorized password reset procedure. The user successfully authenticated after the reset.

**Windows Login Issue – Ticket Resolution**

<img width="975" height="613" alt="image" src="https://github.com/user-attachments/assets/62cd2ecc-7897-4c8b-a691-3620a6c56e46" />


---

### 3. Ticket #002 – Network Connectivity Issue

**Category:** Network  
**Type:** Incident  
**Priority:** High

**Title:** Network Connectivity

**Reported Issue:**

The employee reported being unable to access websites because the workstation appeared to have lost network connectivity.

**Investigation:**

Network connectivity and DNS resolution were tested using `ping` and `nslookup`.

The network connection was available, but DNS resolution was unsuccessful during the simulated incident.

**Resolution:**

The appropriate DNS configuration was restored and the connection was tested again. The employee was able to access websites successfully.

**Network Connectivity – Ticket Resolution**

<img width="975" height="603" alt="image" src="https://github.com/user-attachments/assets/58ef0967-b789-4ab2-a059-76ae42b0c042" />


---

### 4. Ticket #003 – Suspicious Email

**Category:** Security  
**Type:** Incident  
**Priority:** High

**Title:** Suspicious Email Requesting Account Verification

**Reported Issue:**

The employee received an email requesting credential verification through an unfamiliar link. The sender appeared suspicious, and the employee was unsure whether the message was legitimate.

**Investigation:**

The reported email was reviewed for suspicious indicators, including an unfamiliar sender and an unexpected account verification request.

**Resolution:**

The employee was advised not to interact with the message or provide credentials. The email was reported to IT Security and documented as a suspected phishing attempt.

**Suspicious Email – Ticket Resolution**

<img width="975" height="611" alt="image" src="https://github.com/user-attachments/assets/34b4765c-6820-47a4-93d2-b53625d619a5" />

---

### 5. Ticket #004 – Computer Performance Issue

**Category:** Hardware  
**Type:** Incident  
**Priority:** Medium

**Title:** Computer Running Unusually Slowly

**Reported Issue:**

The employee reported that their computer was taking longer than usual to start, applications were responding slowly, and the system was not performing normally.

**Investigation:**

Windows Task Manager was reviewed to identify unnecessary application activity and excessive resource utilization.

**Resolution:**

An unnecessary application was closed, and resource utilization improved. The workstation was monitored during the simulated troubleshooting session.

**Computer Performance – Ticket Resolution**

<img width="975" height="597" alt="image" src="https://github.com/user-attachments/assets/fba0398a-3b21-476a-af0f-e3415b2cb5cd" />


---

### 6. Review Ticket Management Dashboard

The ticket management dashboard was reviewed to verify that the support requests were successfully created and categorized.

The dashboard displayed four tickets:

| Ticket | Category | Priority |
|---|---|---|
| Unable to log into Windows | Account & Access | High |
| Network connectivity | Network | High |
| Suspicious email requesting account verification | Security | High |
| Computer running unusually slowly | Hardware | Medium |

The tickets demonstrated how different types of IT support requests could be tracked and organized through a centralized help desk platform.

**GLPI Ticket Management Dashboard**

<!-- Screenshot: PDF Page 13 — Assistance → Tickets showing all four created support tickets, their categories, priorities, and assigned technicians. -->

---

## Part 5 – Knowledge Base Documentation

### 1. Create Knowledge Base Articles

The GLPI Knowledge Base was used to document common troubleshooting procedures and security guidance.

Knowledge base articles provide employees and support technicians with reusable instructions for resolving frequently reported issues.

Three articles were created to support the simulated help desk environment.

---

### 2. Article #001 – Reporting Phishing Emails

**Purpose:** Provide employees with instructions for identifying and reporting suspicious emails.

**Employee Instructions:**

1. Do not click suspicious links.
2. Do not open unexpected attachments.
3. Report the email to IT Security.
4. If credentials were entered, report it immediately.

**IT Response:**

1. Review the reported email.
2. Assess suspicious indicators.
3. Follow the organization's incident response procedure.
4. Document the incident.
5. Escalate when necessary.

**Reporting Phishing Emails Article**

<img width="975" height="539" alt="image" src="https://github.com/user-attachments/assets/b82fa5e2-3852-400a-8014-af13e1340dcf" />


---

### 3. Article #002 – Troubleshooting Network Connectivity

**Purpose:** Provide a basic troubleshooting procedure for employees experiencing network connectivity problems.

**Symptoms:**

- Websites do not load.
- Network connection appears disconnected.
- DNS resolution fails.

**Troubleshooting Procedure:**

1. Check network connectivity.
2. Run `ipconfig /all`.
3. Verify the default gateway.
4. Test gateway connectivity.
5. Test external connectivity.
6. Test DNS resolution.

**Escalation:**

If connectivity cannot be restored, document the findings and escalate the issue to the network support team.

**Troubleshooting Network Connectivity Article**

<img width="975" height="540" alt="image" src="https://github.com/user-attachments/assets/3500f39a-c22c-42da-83b6-089971d7c06f" />


---

### 4. Article #003 – Windows Password Reset Process

**Purpose:** Document the procedure for handling employee password reset requests.

**Procedure:**

1. Verify the user's identity.
2. Confirm account status.
3. Check whether the account is locked.
4. Perform the authorized password reset.
5. Verify successful authentication.
6. Document the resolution.

**Security:**

Never request or record a user's actual password in a support ticket.

**Windows Password Reset Process Article**

<img width="973" height="532" alt="image" src="https://github.com/user-attachments/assets/abd8e091-b409-4daf-bfc2-52d07d76dc14" />


---

## Part 6 – Database Backup & Service Verification

### 1. Create a Backup Directory

A dedicated directory was created to store database backup files.

```bash
mkdir -p ~/helpdesk-lab/backups
```

This directory was used to keep database backups separate from the main Docker configuration files.

**Database Backup Directory**

<img width="970" height="75" alt="image" src="https://github.com/user-attachments/assets/7d48bab4-a3e1-4280-8424-c41b3eab2595" />


---

### 2. Export the GLPI Database

The MariaDB database was exported using `mariadb-dump` from inside the running database container.

The resulting SQL file contained a database backup that could be used for recovery purposes.

The command used in the lab followed this structure:

```bash
docker-compose exec -T db mariadb-dump \
  -u glpi -p glpi \
  > ~/helpdesk-lab/backups/glpi-database.sql
```

The database password is requested when prompted.

**GLPI Database Export**

<img width="975" height="126" alt="image" src="https://github.com/user-attachments/assets/cc8fe7ea-212d-4e05-8518-a13c03f46eb5" />


---

### 3. Verify the Database Backup

The backup directory was inspected to verify that the SQL file was successfully created.

```bash
ls -lh ~/helpdesk-lab/backups
```

The backup file was then inspected to confirm that it contained SQL database export information.

```bash
head ~/helpdesk-lab/backups/glpi-database.sql
```

The resulting file was approximately 1.2 MB in size.

**Database Backup Verification**

<img width="975" height="470" alt="image" src="https://github.com/user-attachments/assets/a298e376-a5ff-497d-bf79-c4f06340e6cd" />


---

### 4. Stop the Docker Containers

After the database backup was created, the GLPI and MariaDB containers were stopped.

```bash
docker-compose stop
```

The command stopped both services without deleting their persistent volumes.

**Docker Container Shutdown**

<img width="970" height="159" alt="image" src="https://github.com/user-attachments/assets/11468789-e16e-49da-8599-54d2850197d9" />


---

### 5. Verify Application Unavailability

With the containers stopped, the GLPI web interface was accessed again.

The browser displayed a connection error because the application service was no longer running.

This demonstrated that the GLPI interface depended on the availability of its Docker containers.

**GLPI Service Stopped**

<img width="975" height="595" alt="image" src="https://github.com/user-attachments/assets/f89a152d-44c4-43df-85cf-f5ba3398aa91" />


---

### 6. Restart the Docker Containers

The Docker Compose services were started again.

```bash
docker-compose start
```

Both containers returned to the running state.

**Docker Container Restart**

<img width="975" height="153" alt="image" src="https://github.com/user-attachments/assets/ae4b029b-cc4b-47e3-8ab8-acc6b56073fd" />


---

### 7. Verify GLPI Availability After Restart

After restarting the containers, the GLPI web interface was accessed again through the browser.

The authentication page loaded successfully, confirming that the application was accessible after the service restart.

**GLPI Authentication Page After Restart**

<img width="975" height="597" alt="image" src="https://github.com/user-attachments/assets/0ccd44bb-1cbc-464d-8f8a-328eab6e8fd3" />


---

## Results & Conclusion

The lab successfully demonstrated the deployment and configuration of a GLPI help desk environment using Docker Compose and MariaDB.

The project covered the complete process, from installing the container environment to configuring the application, managing simulated support requests, documenting troubleshooting procedures, and performing database backup and service restart operations.

### Key Takeaways

- Installed and configured Docker Engine and Docker Compose on Kali Linux.
- Deployed GLPI and MariaDB using a multi-container Docker environment.
- Configured environment variables, application ports, and persistent storage.
- Accessed and administered the GLPI web interface.
- Configured users, organizational groups, and ITIL ticket categories.
- Created and managed four simulated IT support incidents.
- Practiced ticket categorization, prioritization, investigation, and resolution documentation.
- Created reusable knowledge base articles for common IT support issues.
- Exported and verified a MariaDB database backup.
- Stopped and restarted Docker services to verify application availability.

### Skills Demonstrated

| Technical Area | Skills |
|---|---|
| Linux Administration | Package management, system services, terminal operations |
| Containerization | Docker Engine, Docker Compose, container management |
| Database Management | MariaDB, database configuration, SQL exports |
| IT Service Management | GLPI, ITIL categories, ticket lifecycle |
| Help Desk Operations | Incident management, prioritization, troubleshooting |
| Security Awareness | Phishing identification, account security, password handling |
| Technical Documentation | Knowledge base articles, investigation notes, resolution records |
| Backup & Recovery | Database exports, backup verification, service restart |

### Final Conclusion

This project provided hands-on experience building and operating a centralized IT help desk environment.

Beyond deploying the application, the exercise demonstrated how IT support teams organize incoming requests, investigate technical problems, document resolutions, and maintain reusable troubleshooting procedures.

The lab reinforced the importance of structured incident management, clear technical documentation, service availability, and database backup procedures in an IT support environment.
