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

<!-- Screenshot: PDF Page 1 — Terminal showing ip addr output and eth0/eth1 addresses. -->

---

### 2. Update Package Lists

The Kali Linux package index was updated before installing Docker and its dependencies.

```bash
sudo apt update
```

This ensured that the package manager had access to the latest available package information.

**Package List Update**

<!-- Screenshot: PDF Page 2 — Terminal showing successful apt update and package installation beginning. -->

---

### 3. Install Docker Engine

Docker Engine was installed using the Kali Linux package manager.

```bash
sudo apt install docker.io -y
```

The installation included Docker Engine and its required dependencies.

**Docker Engine Installation**

<!-- Screenshot: PDF Page 2 — Terminal showing docker.io installation and package dependencies. -->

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

<!-- Screenshot: PDF Page 2 — Terminal showing Docker service activation and Docker version 28.5.2. -->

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

<!-- Screenshot: PDF Page 3 — Terminal showing Docker Compose installation and package setup. -->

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

<!-- Screenshot: PDF Page 3 — Terminal displaying the Hello from Docker! confirmation message. -->

**Docker Container Verification**

<!-- Screenshot: PDF Page 4 — Terminal showing docker ps and Docker Compose version output. -->

---

### 7. Configure Docker User Permissions

The current user was added to the Docker group to allow Docker commands to be executed without repeatedly using `sudo`.

```bash
sudo usermod -aG docker $USER
```

The user must log out and back in, or start a new session, for the group membership change to take effect.

**Docker Group Configuration**

<!-- Screenshot: PDF Page 3 — Terminal showing the usermod command. -->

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

<!-- Screenshot: PDF Page 4 — Terminal showing mkdir, cd, and pwd output for /home/dgonz/helpdesk-lab. -->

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

<!-- Screenshot: PDF Page 4 — .env file open in Nano showing the GLPI and MariaDB environment variables. Redact all passwords before publishing. -->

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

<!-- Screenshot: PDF Page 5 — Nano displaying the docker-compose.yml configuration, including MariaDB, GLPI, port mapping, and persistent volumes. -->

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

<!-- Screenshot: PDF Page 5 — Terminal showing ls -la output with docker-compose.yml and .env. -->

---

### 4. Deploy the GLPI and MariaDB Containers

Docker Compose was used to download the required images and deploy both services.

```bash
docker-compose up -d
```

The `-d` option runs the containers in detached mode, allowing them to operate in the background.

The deployment process downloaded the GLPI and MariaDB images and initialized the containers.

**Docker Compose Deployment**

<!-- Screenshot: PDF Page 6 — Terminal showing docker-compose up -d and image download progress. -->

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

<!-- Screenshot: PDF Page 6 — Terminal showing both helpdesk-glpi and helpdesk-db containers running. -->

---

### 6. Monitor GLPI Initialization

The GLPI container logs were inspected to monitor application initialization and database connectivity.

```bash
docker-compose logs -f glpi
```

The logs showed the creation of required GLPI directories, database readiness checks, and the automatic installation process.

The application waited until the MariaDB service became available before proceeding.

**GLPI Container Initialization**

<!-- Screenshot: PDF Page 7 — Terminal showing GLPI directory creation, database readiness checks, and automatic installation. -->

---

### 7. Inspect MariaDB Initialization

The MariaDB container logs were reviewed to verify that the database service initialized successfully.

```bash
docker-compose logs db
```

The output displayed database initialization, InnoDB startup, and MariaDB server activity.

Some system-level warnings appeared during initialization, but the database files were initialized and the service proceeded with startup.

**MariaDB Database Initialization**

<!-- Screenshot: PDF Page 8 — Terminal showing MariaDB initialization logs, database file creation, and InnoDB startup. -->

---

## Part 3 – GLPI Web Interface & Administrative Configuration

### 1. Access the GLPI Web Interface

Once the containers were running and the application initialization completed, the GLPI web interface was accessed through a browser.

```text
http://192.168.56.103:8080
```

The GLPI authentication page confirmed that the web application was accessible through the host-only network.

**GLPI Authentication Page**

<!-- Screenshot: PDF Page 9 — Browser showing the GLPI login page. -->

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

<!-- Screenshot: PDF Page 9 — Browser showing the GLPI dashboard and initial security warning about changing the default password. -->

---

### 3. Review User Accounts

The user management section was accessed through:

**Administration → Users**

Several accounts were available in the environment, including the administrative account and simulated employee accounts.

These accounts represented different users who could submit IT support requests.

**GLPI User Management**

<!-- Screenshot: PDF Page 10 — Administration → Users showing the configured GLPI user accounts. -->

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

<!-- Screenshot: PDF Page 10 — Administration → Groups showing IT Support, Human Resources, Finance, and Operations. -->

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

<!-- Screenshot: PDF Page 10 — Setup → Dropdowns → ITIL Categories showing the seven configured categories. -->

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

<!-- Screenshot: PDF Pages 11–12 — GLPI ticket creation screens showing ticket descriptions and configuration fields. -->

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

<!-- Screenshot: PDF Page 13 — Ticket detail showing Unable to log into Windows, investigation, resolution, and ticket information. -->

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

<!-- Screenshot: PDF Page 14 — Ticket detail showing the Network Connectivity ticket, investigation, resolution, and Solved status. -->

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

<!-- Screenshot: PDF Page 14 — Ticket detail showing Suspicious email requesting account verification, investigation, resolution, and Solved status. -->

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

<!-- Screenshot: PDF Page 15 — Ticket detail showing Computer running unusually slowly, investigation, resolution, and Medium priority. -->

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

**GLPI Knowledge Base**

<!-- Screenshot: PDF Page 15 — Tools → Knowledge Base showing the Reporting Phishing Emails article and its contents. -->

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

<!-- Screenshot: PDF Page 15 — Knowledge Base article showing employee instructions and IT response procedures. -->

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

<!-- Screenshot: PDF Page 16 — Knowledge Base article showing symptoms, troubleshooting steps, and escalation instructions. -->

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

<!-- Screenshot: PDF Page 16 — Knowledge Base article showing the password reset procedure and security guidance. -->

---

## Part 6 – Database Backup & Service Verification

### 1. Create a Backup Directory

A dedicated directory was created to store database backup files.

```bash
mkdir -p ~/helpdesk-lab/backups
```

This directory was used to keep database backups separate from the main Docker configuration files.

**Database Backup Directory**

<!-- Screenshot: PDF Page 17 — Terminal showing the creation of the backups directory. -->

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

<!-- Screenshot: PDF Page 17 — Terminal showing the mariadb-dump command exporting the GLPI database to backups/glpi-database.sql. Redact the password. -->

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

<!-- Screenshot: PDF Page 17 — Terminal showing the SQL backup file size and its contents. Redact any sensitive database information. -->

---

### 4. Stop the Docker Containers

After the database backup was created, the GLPI and MariaDB containers were stopped.

```bash
docker-compose stop
```

The command stopped both services without deleting their persistent volumes.

**Docker Container Shutdown**

<!-- Screenshot: PDF Page 18 — Terminal showing docker-compose stop and both containers changing to Stopped. -->

---

### 5. Verify Application Unavailability

With the containers stopped, the GLPI web interface was accessed again.

The browser displayed a connection error because the application service was no longer running.

This demonstrated that the GLPI interface depended on the availability of its Docker containers.

**GLPI Service Stopped**

<!-- Screenshot: PDF Page 18 — Browser showing that the GLPI page cannot be reached after stopping the containers. -->

---

### 6. Restart the Docker Containers

The Docker Compose services were started again.

```bash
docker-compose start
```

Both containers returned to the running state.

**Docker Container Restart**

<!-- Screenshot: PDF Page 18 — Terminal showing docker-compose start and both helpdesk-glpi and helpdesk-db containers changing to Started. -->

---

### 7. Verify GLPI Availability After Restart

After restarting the containers, the GLPI web interface was accessed again through the browser.

The authentication page loaded successfully, confirming that the application was accessible after the service restart.

**GLPI Authentication Page After Restart**

<!-- Screenshot: PDF Page 19 — Browser showing the restored GLPI login page. Do not publish exposed credentials. -->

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
