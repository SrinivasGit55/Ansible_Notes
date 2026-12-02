# Ansible – Day 5: Custom Outputs, Lookups, Execution Strategies, LAMP Stack and Application Deployment

## 1. Displaying Custom Outputs Using the Debug Module

Ansible provides the `ansible.builtin.debug` module to display messages, variables and system information while executing a playbook. It is useful when checking whether a task is receiving the expected values, inspecting managed-node information and troubleshooting automation.

For example, when managing multiple Linux servers, we may need to know their hostnames, operating-system families, memory information and package managers. Instead of manually connecting to each server and running separate Linux commands, Ansible can collect the information and display selected values in a single playbook execution.

### Example: Display system information

```yaml
---
- name: Display managed node information
  hosts: all
  gather_facts: true

  tasks:
    - name: Display server details
      ansible.builtin.debug:
        msg:
          - "Hostname: {{ ansible_facts['hostname'] }}"
          - "Operating System: {{ ansible_facts['distribution'] }}"
          - "OS Family: {{ ansible_facts['os_family'] }}"
          - "Package Manager: {{ ansible_facts['pkg_mgr'] }}"
          - "Total Memory: {{ ansible_facts['memtotal_mb'] }} MB"
          - "Free Memory: {{ ansible_facts['memfree_mb'] }} MB"
          - "Virtual CPUs: {{ ansible_facts['processor_vcpus'] }}"
```

### Understanding the example

- `hosts: all` executes the play against all hosts selected from the inventory.
- `gather_facts: true` collects system information before executing the tasks.
- `ansible.builtin.debug` displays the requested information.
- `ansible_facts` contains the facts collected from the managed node.
- Jinja2 expressions (`{{ }}`) allow us to insert variable values into messages.

The available facts depend on the managed operating system and the information collected by Ansible. We can inspect the actual facts returned by a server before using a particular fact in a playbook.

### Debug module with a variable

We can also display a specific variable without constructing a custom message.

```yaml
- name: Display operating system family
  ansible.builtin.debug:
    var: ansible_facts['os_family']
```

### Practical scenario

Suppose an inventory contains ten servers running different Linux distributions. Before installing application dependencies, we can use Ansible to identify each server's operating-system family and package manager.

This helps us understand the environment and prepare the appropriate installation tasks.

## 2. Gathering System Information Using the Setup Module

The `ansible.builtin.setup` module collects system facts from managed nodes. These facts provide information about the operating system, hostname, network interfaces, memory, processors, architecture and other system properties.

Ansible normally runs the setup module automatically at the beginning of a play when fact gathering is enabled.

We can also execute it independently using an ad hoc command.

### Example: Gather facts from all managed nodes

```bash
ansible all -m ansible.builtin.setup
```

This command collects and displays the available facts from all hosts in the selected inventory.

### Example: Filter selected facts

```bash
ansible all -m ansible.builtin.setup -a "filter=ansible_*_mb"
```

This example filters the output to show facts matching the memory-related pattern.

### Difference between Setup and Debug

| Module | Purpose |
|---|---|
| `ansible.builtin.setup` | Collects system facts from managed nodes. |
| `ansible.builtin.debug` | Displays selected messages, variables or collected facts. |

Both modules are useful during automation and troubleshooting. The setup module gathers the information, while the debug module helps us inspect the information we need.

## 3. Introduction to Jinja2 Templates

Jinja2 is a templating language used by Ansible to generate dynamic content. It allows us to insert variables, facts and expressions into configuration files instead of maintaining separate static files for every server.

In a real environment, different servers may require different configuration values. For example, development, testing and production environments may use different application names, ports, database endpoints and environment settings.

Instead of manually creating a separate configuration file for each environment, we can maintain one template and allow Ansible to generate the appropriate configuration using variables.

### Example: Jinja2 template

Create a template named `application.conf.j2`:

```jinja2
server_name={{ ansible_facts['hostname'] }}
environment={{ deployment_environment }}
application_port={{ application_port }}
```

The `.j2` extension is commonly used to identify Jinja2 template files.

### Example: Ansible playbook

```yaml
---
- name: Generate application configuration
  hosts: all
  gather_facts: true

  vars:
    deployment_environment: testing
    application_port: 8080

  tasks:
    - name: Deploy application configuration
      ansible.builtin.template:
        src: application.conf.j2
        dest: /etc/application/application.conf
        owner: root
        group: root
        mode: '0644'
```

### Understanding the template module

- `src` identifies the template file on the Ansible control node.
- `dest` identifies where the generated configuration file should be placed on the managed node.
- `owner` and `group` define file ownership.
- `mode` defines file permissions.

Ansible processes the Jinja2 template on the control node, replaces the variables with their values and transfers the generated file to the managed node.

### Practical scenario

Consider an application deployed across development, testing and production environments.

The application may use:

- Different database endpoints.
- Different application ports.
- Different environment names.
- Different service URLs.

We can maintain a common template and provide environment-specific variables. This reduces duplicate configuration files and makes application deployment easier to maintain.

**Important distinction:**

- `debug` displays information in Ansible output.
- `template` generates and deploys a file.
- Jinja2 processes variables and expressions inside the template.

## 4. Ansible Lookup Plugins

Lookup plugins allow Ansible to retrieve data from different sources while processing variables and templates.

Depending on the lookup plugin, data can be obtained from files, environment variables, URLs, commands and other supported sources.

The source example demonstrates the `file` lookup, which reads the contents of a file available on the Ansible control node.

### Example: Local file

Create a file named `cs.txt` on the Ansible control node:

```text
user=raham
client=swiggy
```

Now create a playbook:

```yaml
---
- name: Read local file using lookup
  hosts: all
  gather_facts: false

  vars:
    file_content: "{{ lookup('ansible.builtin.file', '/root/cs.txt') }}"

  tasks:
    - name: Display file content
      ansible.builtin.debug:
        var: file_content
```

### Understanding the example

- `lookup('ansible.builtin.file', ...)` reads the specified file.
- `/root/cs.txt` is the file path on the control node.
- `file_content` stores the returned file content.
- The debug module displays the stored value.

**Important:** The file lookup reads the file from the Ansible control node, not from the managed node.

If the file exists only on a managed server, the file lookup will not automatically read it from that server. We would need an appropriate remote file-reading task or module instead.

### Practical uses of lookup plugins

Lookup plugins are useful when automation needs to retrieve values from sources such as:

- Local configuration files.
- Environment variables.
- URLs.
- Other supported data sources.

For sensitive information such as passwords and API credentials, use Ansible Vault or an appropriate secrets-management system rather than storing credentials in ordinary plaintext files.

## 5. Ansible Execution Strategies

Execution strategies control how Ansible executes tasks across multiple managed nodes.

By default, Ansible uses the `linear` strategy. We can select another strategy when the execution requirements are different.

Understanding execution strategies is important when managing multiple servers because task execution order can affect application deployment, configuration changes and service availability.

### 5.1 Linear Strategy

The `linear` strategy is the default Ansible execution strategy.

Ansible executes a task across the applicable hosts before moving to the next task. The execution is coordinated within the current host batch and is subject to the configured fork limit.

For example, suppose we have three web servers and two tasks:

1. Install Apache.
2. Start Apache.

With the linear strategy, Ansible completes the Apache installation task across the applicable hosts before proceeding to the service-start task.

Example:

```yaml
---
- name: Configure Apache servers
  hosts: webservers
  strategy: linear

  tasks:
    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

The package and service names must match the target operating system. The example above uses Amazon Linux/RHEL-family names.

### 5.2 Free Strategy

The `free` strategy allows each managed host to execute tasks independently.

A host does not have to wait for the other hosts to finish the current task before proceeding to its next task.

For example:

- Server 1 completes Apache installation quickly and proceeds to the next task.
- Server 2 takes longer to install Apache.
- Server 1 can continue its playbook execution without waiting for Server 2.

Example:

```yaml
---
- name: Configure web servers independently
  hosts: webservers
  strategy: free

  tasks:
    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

The `free` strategy does not guarantee that every server executes at exactly the same time. It allows hosts to progress independently according to their execution speed and available resources.

### 5.3 Host Pinned Strategy

The `host_pinned` strategy allows a host to progress through its play without being interrupted by tasks running for another host.

It behaves similarly to the free strategy, but it manages host execution according to the available fork slots and batch configuration.

This strategy is useful when a host should complete its play before another waiting host is allowed to take its execution slot.

### 5.4 Debug Strategy

The `debug` strategy is an execution strategy intended for interactive debugging of playbook tasks.

It can help inspect task execution and troubleshoot failures.

It is different from the `ansible.builtin.debug` module:

- The debug strategy controls how tasks are executed for debugging.
- The debug module displays messages and variable values.

### 5.5 Rolling Deployments Using Serial

Rolling deployment is not a separate execution strategy. Ansible provides the `serial` keyword to control how many hosts are processed in each batch.

For example, suppose an application runs on six production servers. We do not necessarily want to update all six servers at the same time because that could affect application availability.

We can use `serial: 2` to update two servers at a time.

```yaml
---
- name: Rolling application deployment
  hosts: webservers
  serial: 2

  tasks:
    - name: Display deployment target
      ansible.builtin.debug:
        msg: "Deploying application on {{ inventory_hostname }}"
```

Ansible completes the play for the first two hosts before moving to the next two hosts.

### Execution strategy comparison

| Strategy or keyword | Purpose |
|---|---|
| `linear` | Executes tasks in a coordinated order across the current host batch. |
| `free` | Allows each host to progress through tasks independently. |
| `host_pinned` | Allows a host to progress through its play without interruption by another host's tasks. |
| `debug` strategy | Supports interactive task debugging. |
| `serial` | Controls the number of hosts processed in each batch. It is a play keyword, not a strategy. |

### Practical DevOps scenario

When deploying an application to production servers, we may want to update only a small number of servers at a time.

Using `serial`, we can perform rolling deployments and reduce the risk of making every application server unavailable during an update.

## 6. Disabling Automatic Fact Gathering

Ansible gathers system facts automatically at the beginning of a play by default.

However, some playbooks do not require system information. In such situations, we can disable automatic fact gathering using:

```yaml
gather_facts: false
```

### Example

```yaml
---
- name: Execute tasks without automatic fact gathering
  hosts: all
  gather_facts: false

  tasks:
    - name: Display a message
      ansible.builtin.debug:
        msg: "Executing automation without gathering system facts."
```

This avoids the fact-gathering step when the playbook does not need those values.

### When should we use it?

It can be useful when:

- The playbook only performs simple tasks.
- No operating-system facts are required.
- We want to avoid unnecessary fact-gathering overhead.
- The playbook manages a large number of servers and does not depend on system facts.

### Important consideration

If a playbook uses facts such as `ansible_facts['os_family']`, those facts must be available.

When automatic gathering is disabled, we can gather facts manually using the setup module:

```yaml
- name: Gather facts when required
  ansible.builtin.setup:
```

Therefore, disabling fact gathering is not a rule for every production environment. It depends on whether the playbook needs system facts.

## 7. LAMP Stack and Application Dependencies

A LAMP stack is a common web application environment made up of four components:

| Component | Technology | Purpose |
|---|---|---|
| L | Linux | Operating system that hosts the application. |
| A | Apache | Web server that handles HTTP requests and serves web content. |
| M | MySQL | Relational database used to store application data. |
| P | PHP | Server-side programming language used to develop web applications. |

These components work together to provide an environment for hosting dynamic web applications.

### How the components work together

1. Linux provides the operating-system environment.
2. Apache receives HTTP requests from users.
3. PHP processes application logic on the server.
4. MySQL stores and retrieves application data.
5. Apache returns the application response to the user.

Python can also be used to develop web applications, but replacing PHP with Python creates a different application stack. Python is not the P in the traditional LAMP acronym.

### Installing packages using Ansible

Ansible can install multiple application dependencies through a playbook.

Package names differ between operating systems, so the playbook must use the appropriate names for the target distribution.

#### Ubuntu/Debian example

```yaml
---
- name: Install LAMP components on Ubuntu
  hosts: webservers
  become: true
  gather_facts: true

  tasks:
    - name: Install Apache, MySQL and PHP
      ansible.builtin.apt:
        name:
          - apache2
          - mysql-server
          - php
          - libapache2-mod-php
          - php-mysql
        state: present
        update_cache: true
```

#### Amazon Linux / RHEL-family example

```yaml
---
- name: Install web application dependencies
  hosts: webservers
  become: true
  gather_facts: true

  tasks:
    - name: Install Apache, MariaDB and PHP
      ansible.builtin.dnf:
        name:
          - httpd
          - mariadb-server
          - php
          - php-mysqlnd
        state: present
```

The second example uses MariaDB, a MySQL-compatible database. If an application specifically requires Oracle MySQL, install the appropriate MySQL packages and repositories for the target operating system.

### Generic package module

Ansible also provides the `ansible.builtin.package` module.

```yaml
- name: Install Python
  ansible.builtin.package:
    name: python3
    state: present
```

The package module uses the package manager detected on the managed node. However, it does not automatically resolve differences in package names between Linux distributions.

### Package state options

| State | Purpose |
|---|---|
| `present` | Ensures that the package is installed. |
| `latest` | Ensures that the latest available package version is installed. |
| `absent` | Ensures that the package is removed. |

Using Ansible for package management allows us to maintain consistent application dependencies across multiple servers.

## 8. Deploying a Frontend Application Using Apache and Git

Ansible can automate the deployment of application source code from a Git repository to web servers.

The example in this session uses a Netflix-style frontend application. It contains frontend files and does not include backend application logic or database integration.

The deployment process consists of the following steps:

1. Install Apache on the managed servers.
2. Start and enable the Apache service.
3. Clone the application repository from GitHub.
4. Place the application files in the Apache document root.
5. Test the application through the server's public IP address.
6. Repeat the deployment on development servers.

### Step 1: Install Apache and Git

The package names differ between Ubuntu and Amazon Linux.

#### Ubuntu/Debian

```yaml
- name: Install Apache and Git
  ansible.builtin.apt:
    name:
      - apache2
      - git
    state: present
    update_cache: true
```

#### Amazon Linux / RHEL-family

```yaml
- name: Install Apache and Git
  ansible.builtin.dnf:
    name:
      - httpd
      - git
    state: present
```

### Step 2: Start Apache

For Ubuntu:

```yaml
- name: Start and enable Apache
  ansible.builtin.service:
    name: apache2
    state: started
    enabled: true
```

For Amazon Linux:

```yaml
- name: Start and enable Apache
  ansible.builtin.service:
    name: httpd
    state: started
    enabled: true
```

### Step 3: Clone the application repository

The `ansible.builtin.git` module manages Git repositories on managed nodes.

```yaml
- name: Clone application repository
  ansible.builtin.git:
    repo: GITHUB_REPOSITORY_URL
    dest: /opt/netflix-app
    version: main
```

Replace `GITHUB_REPOSITORY_URL` with the actual repository URL.

The `version` parameter identifies the branch, tag or commit to check out. Using an explicit version makes deployments more predictable.

The Git executable must be available on the managed node where the repository is cloned.

### Step 4: Deploy application files to Apache

For a frontend application whose files are stored inside the repository, we can copy the required files into the Apache document root.

Example:

```yaml
- name: Copy frontend files to Apache document root
  ansible.builtin.copy:
    src: /opt/netflix-app/
    dest: /var/www/html/
    remote_src: true
    owner: root
    group: root
    mode: preserve
```

The trailing slash in the source path indicates that the contents of the source directory should be copied into the destination directory.

The example assumes that the repository's frontend files are directly inside `/opt/netflix-app`. If the actual application has a separate directory such as `dist` or `build`, use that directory as the source instead.

### Step 5: Test the application

After deployment, access the application using the public IP address or DNS name of the web server:

```text
http://SERVER_PUBLIC_IP/
```

For example, if the application is deployed on multiple testing servers, test each server to confirm that Apache is serving the application correctly.

For cloud environments, also verify:

- The server is running.
- Apache is active.
- The required inbound HTTP port is allowed by the security group or network firewall.
- The application files exist in the document root.
- The server's public IP or DNS name is reachable.

### Deploying to testing and development environments

Ansible inventory groups allow us to target different environments without manually editing the playbook.

Example inventory:

```ini
[testing]
test1
test2

[development]
dev1
dev2
```

Deploy to testing:

```bash
ansible-playbook deploy.yml -i inventory.ini -l testing
```

Deploy to development:

```bash
ansible-playbook deploy.yml -i inventory.ini -l development
```

The same playbook can be reused for different environments by changing the selected inventory group.

### Practical DevOps connection

In a CI/CD workflow, Jenkins can retrieve the source code, build the application and execute tests. Ansible can then configure the target servers and deploy the application.

This separates application build activities from server configuration and deployment automation.

The frontend example demonstrates basic deployment. A complete production application may also require backend services, database configuration, environment variables, reverse-proxy configuration, TLS certificates and monitoring.

## 9. Installing and Configuring Apache Tomcat Using Ansible

Apache Tomcat is a Java-based web application server used to deploy and run Java web applications.

Ansible can automate Tomcat installation and configuration across multiple managed servers. Instead of manually downloading and configuring Tomcat on every server, we can use a playbook to perform the same operations consistently.

The installation workflow covered here includes:

1. Download the Tomcat archive.
2. Extract the archive.
3. Prepare the installation directory.
4. Install a compatible Java runtime.
5. Configure Tomcat users and roles.
6. Configure the Tomcat Manager application access.
7. Start and enable Tomcat.
8. Verify access to the application server.

### 9.1 Check Java and Tomcat compatibility

The Java version must be compatible with the selected Tomcat release.

| Tomcat major version | Minimum Java version |
|---|---|
| Tomcat 9.0.x | Java 8 |
| Tomcat 10.1.x | Java 11 |
| Tomcat 11.0.x | Java 17 |

For a new installation, choose a currently supported Tomcat patch release and verify the requirements for that exact release.

Also consider application compatibility before upgrading Tomcat. Tomcat 10 and later use Jakarta EE APIs, which means applications using older `javax.*` packages may require migration to `jakarta.*`.

### 9.2 Download Tomcat using the Get URL module

The `ansible.builtin.get_url` module downloads files from a remote URL to the managed node.

Example:

```yaml
- name: Download Tomcat archive
  ansible.builtin.get_url:
    url: TOMCAT_DOWNLOAD_URL
    dest: /tmp/apache-tomcat.tar.gz
    mode: '0644'
```

Replace `TOMCAT_DOWNLOAD_URL` with the official download URL for the selected Tomcat release.

For additional integrity checking, use the checksum published for the exact archive:

```yaml
- name: Download Tomcat with checksum verification
  ansible.builtin.get_url:
    url: TOMCAT_DOWNLOAD_URL
    dest: /tmp/apache-tomcat.tar.gz
    checksum: "sha512:EXPECTED_SHA512_CHECKSUM"
    mode: '0644'
```

The checksum must match the downloaded archive. Do not reuse a checksum from another version.

### 9.3 Extract the Tomcat archive

The original Linux command for extracting a compressed archive is:

```bash
tar -zxvf apache-tomcat.tar.gz
```

This command is valid. However, Ansible provides the `ansible.builtin.unarchive` module for archive extraction.

Example:

```yaml
- name: Extract Tomcat archive
  ansible.builtin.unarchive:
    src: /tmp/apache-tomcat.tar.gz
    dest: /opt/
    remote_src: true
```

Here:

- `src` identifies the archive on the managed node.
- `dest` identifies the extraction directory.
- `remote_src: true` tells Ansible that the archive already exists on the managed node.

After extraction, the directory name normally contains the Tomcat version.

We can maintain a stable installation path such as `/opt/tomcat` rather than depending on a version-specific directory name.

### 9.4 Prepare the Tomcat installation directory

A dedicated Tomcat account should be used to run the application server.

Tomcat should not normally run as the root user. Running application services with a dedicated account limits the permissions available to the application process.

A basic user and group creation example:

```yaml
- name: Create Tomcat group
  ansible.builtin.group:
    name: tomcat
    state: present

- name: Create Tomcat service user
  ansible.builtin.user:
    name: tomcat
    group: tomcat
    home: /opt/tomcat
    shell: /usr/sbin/nologin
    create_home: false
    system: true
```

After extracting the archive and preparing the installation directory, assign suitable ownership and permissions.

Example:

```yaml
- name: Set Tomcat installation ownership
  ansible.builtin.file:
    path: /opt/tomcat
    owner: root
    group: tomcat
    recurse: true
```

The Tomcat process should have write access only to the directories that require it, such as logs, temporary files and work directories. Configuration and application files should not be unnecessarily writable by the Tomcat service account.

The exact ownership and permissions depend on the installation layout and deployment method.

### 9.5 Install a compatible Java runtime

Tomcat requires a compatible Java runtime.

For example, a Tomcat 11 installation requires Java 17 or later.

Ubuntu/Debian example:

```yaml
- name: Install Java 17
  ansible.builtin.apt:
    name: openjdk-17-jre
    state: present
    update_cache: true
```

Amazon Linux / RHEL-family example:

```yaml
- name: Install Java 17
  ansible.builtin.dnf:
    name: java-17-amazon-corretto-headless
    state: present
```

The package name depends on the distribution and available repositories. Verify the installed Java version:

```bash
java -version
```

### 9.6 Configure tomcat-users.xml

Tomcat provides a Manager application that allows administrators to manage deployed web applications.

The `tomcat-users.xml` file can define users and assign roles that control access to the Manager application.

The two roles used in the original example are:

| Role | Purpose |
|---|---|
| `manager-gui` | Provides access to the browser-based Tomcat Manager interface. |
| `manager-script` | Provides access to the text-based Manager interface used by scripts and automation. |

Example XML structure:

```xml
<tomcat-users>
    <role rolename="manager-gui"/>
    <role rolename="manager-script"/>

    <user username="admin"
          password="REPLACE_WITH_SECURE_SECRET"
          roles="manager-gui"/>
</tomcat-users>
```

This is an illustrative configuration. Replace the placeholder with a securely managed credential.

For production environments:

- Store passwords using Ansible Vault or an approved secrets manager.
- Avoid hardcoding credentials in playbooks or Git repositories.
- Create separate accounts for human administration and automation.
- Assign only the roles required by each account.
- Restrict access to the Manager application to trusted network locations.

The `manager-gui` and `manager-script` roles should not automatically be assigned to the same account. Grant each role only when it is needed.

### 9.7 Copy tomcat-users.xml to the Tomcat configuration directory

The original workflow prepares the configuration file on the control node and copies it to the managed server.

Example:

```yaml
- name: Deploy Tomcat users configuration
  ansible.builtin.copy:
    src: tomcat-users.xml
    dest: /opt/tomcat/conf/tomcat-users.xml
    owner: root
    group: tomcat
    mode: '0640'
```

The source file must exist on the Ansible control node relative to the playbook or the configured file search path.

For production deployments, a Jinja2 template is another useful option because it allows credentials and environment-specific values to be supplied through variables.

### 9.8 Configure context.xml and Manager access

Tomcat uses context configuration files to define application-specific settings.

The original workflow modifies a `context.xml` file and copies it into the Tomcat configuration directory.

However, the exact XML contents and the two lines mentioned in the original example are not available. Therefore, those particular line removals cannot be safely reproduced.

One important security detail is that Tomcat's Manager application restricts remote access by default. Its configuration can use a `RemoteCIDRValve` to control which IP addresses are permitted to access the management interface.

For example, a Manager context can contain an access restriction similar to:

```xml
<Context>
    <Valve className="org.apache.catalina.valves.RemoteCIDRValve"
           allow="127.0.0.0/8,::1/128" />
</Context>
```

This example allows localhost access only. If remote administration is required, configure the allowed CIDR ranges for the trusted administrator or automation network.

Do not remove the access restriction simply to make the Manager application accessible from the public internet.

### 9.9 Configure Tomcat as a systemd service

The original workflow starts Tomcat by executing its startup script.

The startup script is useful for understanding how Tomcat can be launched, but a persistent server should be managed through the operating system's service manager.

On Linux systems using systemd, we can create a service unit.

Example service file: `/etc/systemd/system/tomcat.service`

```ini
[Unit]
Description=Apache Tomcat Application Server
After=network.target

[Service]
Type=simple
User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"

ExecStart=/opt/tomcat/bin/catalina.sh run
ExecStop=/opt/tomcat/bin/catalina.sh stop

Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

The `JAVA_HOME` path is an example for an Ubuntu installation. Use the actual Java installation path on the target server. Also ensure that the Tomcat installation path and file permissions match the environment.

### Reload systemd and start Tomcat

```bash
systemctl daemon-reload
systemctl start tomcat
systemctl enable tomcat
systemctl status tomcat
```

These commands:

- Reload systemd unit definitions.
- Start the Tomcat service.
- Enable automatic startup during system boot.
- Display the current service status.

The equivalent Ansible task is:

```yaml
- name: Start and enable Tomcat
  ansible.builtin.systemd_service:
    name: tomcat
    state: started
    enabled: true
    daemon_reload: true
```

The service unit must already exist before this task runs.

### 9.10 Understanding nohup and Ansible asynchronous execution

The original explanation refers to a `nohup` module.

There is no built-in Ansible module named `nohup`.

`nohup` is a Linux command that allows a process to continue running after the terminal session ends.

Ansible also provides asynchronous task execution through the `async` and `poll` parameters.

Example:

```yaml
- name: Execute a long-running command
  ansible.builtin.command: /usr/bin/some-command
  async: 3600
  poll: 0
```

This starts the task asynchronously without waiting for it to finish immediately.

However, asynchronous execution is not a replacement for service management. For Tomcat, managing the application through systemd is generally a better approach because it supports service status, startup at boot, shutdown and restart operations.

### 9.11 Verify Tomcat

After starting the service, check its status:

```bash
systemctl status tomcat
```

Check whether Tomcat is listening on its configured port:

```bash
ss -tulnp
```

The default Tomcat HTTP connector commonly uses port `8080`, unless it has been changed.

Access the server using:

```text
http://SERVER_PUBLIC_IP:8080/
```

For a cloud server, also check the network security configuration. The required inbound port must be allowed only from the intended source addresses.

Avoid exposing the Tomcat Manager application to unrestricted public access.

## 10. Jenkins and Ansible in a DevOps Deployment Workflow

Jenkins and Ansible can work together as part of a CI/CD pipeline.

They perform different responsibilities:

| Tool | Responsibility |
|---|---|
| Git | Stores and manages application source code. |
| Jenkins | Automates build, test and pipeline execution. |
| Maven | Builds Java applications and manages dependencies. |
| Ansible | Automates server configuration, software installation and deployment. |
| Apache / Tomcat | Hosts and runs the deployed application. |

### Example workflow

1. A developer pushes application changes to GitHub.
2. Jenkins detects the change and starts the pipeline.
3. Jenkins retrieves the source code.
4. Maven builds the application when required.
5. Automated tests execute.
6. The build artifact is prepared for deployment.
7. Jenkins invokes an Ansible playbook.
8. Ansible configures the target servers and deploys the application.
9. The application is verified on the target environment.

This approach separates application build activities from infrastructure and server configuration tasks.

Ansible can also be executed independently without Jenkins. Jenkins is an integration option for automating the overall CI/CD workflow.

## 11. Important Commands Reference

### Ansible facts and debugging

```bash
# Gather facts from all managed nodes
ansible all -m ansible.builtin.setup

# Display selected memory-related facts
ansible all -m ansible.builtin.setup -a "filter=ansible_*_mb"
```

### Playbook execution

```bash
# Execute a playbook
ansible-playbook playbook.yml

# Execute against a selected inventory
ansible-playbook -i inventory.ini playbook.yml

# Execute against a selected inventory group
ansible-playbook -i inventory.ini deploy.yml -l testing
```

### Linux service management

```bash
# Start Tomcat
systemctl start tomcat

# Stop Tomcat
systemctl stop tomcat

# Restart Tomcat
systemctl restart tomcat

# Enable Tomcat at system startup
systemctl enable tomcat

# Check Tomcat service status
systemctl status tomcat
```

### Network verification

```bash
# Check listening ports
ss -tulnp

# Check whether Tomcat responds locally
curl -I http://localhost:8080/
```

## 12. Practical DevOps Understanding

The concepts covered in this session connect to several common server automation activities.

- **System information:** Ansible facts help identify server properties before performing configuration tasks.
- **Custom output:** The debug module helps inspect values during automation and troubleshooting.
- **Dynamic configuration:** Jinja2 templates allow the same configuration structure to be reused across multiple environments.
- **Lookup plugins:** Lookups provide access to data sources needed during playbook execution.
- **Execution strategies:** Linear and free strategies control how tasks progress across managed nodes.
- **Rolling deployment:** The `serial` keyword allows application updates to be performed in batches.
- **Application dependencies:** Ansible can install web servers, databases, programming runtimes and other packages.
- **Frontend deployment:** The Git module can retrieve application code, and Ansible can deploy it to Apache.
- **Tomcat automation:** Ansible can automate Java runtime installation, Tomcat configuration and service management.
- **CI/CD integration:** Jenkins can invoke Ansible after building and testing an application.

The main advantage is consistency. Instead of manually repeating installation and configuration steps on every server, we can describe the required state in playbooks and apply the same automation to multiple environments.

## 13. Important Points to Remember

1. The setup module collects system facts, while the debug module displays selected information.
2. Jinja2 is used to generate dynamic content, and the Ansible template module deploys rendered configuration files.
3. The file lookup reads files from the Ansible control node.
4. Linear is the default execution strategy.
5. Free allows hosts to progress through tasks independently.
6. Host-pinned is another available execution strategy.
7. Rolling deployment is commonly implemented using `serial`, not a separate strategy.
8. `gather_facts: false` skips automatic fact collection; facts must be gathered separately if needed.
9. LAMP stands for Linux, Apache, MySQL and PHP. Python is an alternative application runtime, not the P in LAMP.
10. Package names and service names can differ between Ubuntu and Amazon Linux.
11. The Git module can retrieve application source code from a repository.
12. Tomcat requires a compatible Java runtime.
13. The `unarchive` module is an Ansible-native alternative to extracting archives with shell commands.
14. Tomcat should run under a dedicated service account rather than root.
15. Tomcat Manager access must be protected with strong credentials and network restrictions.
16. A systemd service is a maintainable way to manage Tomcat as a persistent application service.
17. Jenkins and Ansible can be integrated to automate application build and deployment workflows.

---

**End of Ansible Day 5 Notes**
