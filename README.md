# iam · keycloak · active-directory · ldap · docker · windows-server · identity-management · authentication · cybersecurity
# 1. Project Overview

Hands-on IAM project integrating Keycloak with Microsoft Active Directory using LDAP federation, Docker, and Windows Server. Demonstrates user synchronization, LDAP authentication, and centralized identity management.

The objective was to build a practical Identity and Access Management (IAM) lab where Active Directory serves as the central identity store, while Keycloak provides a centralized authentication interface.

I deployed Keycloak using Docker, configured LDAP federation with my Windows Server Active Directory environment, synchronized users, and successfully authenticated to Keycloak using existing AD credentials.

# Project objectives
Deploy Keycloak locally using Docker.
Configure a Windows Server Active Directory environment.
Create a dedicated LDAP service account.
Establish LDAP connectivity between Keycloak and Active Directory.
Configure LDAP user federation.
Synchronize Active Directory users into Keycloak.
Validate LDAP connectivity and authentication.
Successfully authenticate using AD credentials.
Prepare the environment for future Single Sign-On (SSO) integration.
Project status

Completed: LDAP federation and Active Directory authentication.

Planned: Integrating applications using OpenID Connect (OIDC) to demonstrate SSO.

# 2. Technologies Used
# Technology	                         Purpose
Windows Server	                     Hosts Active Directory Domain Services
Active Directory Domain Services	 Central identity directory
Hyper-V	                             Virtualization platform for Windows Server
Docker Desktop	                     Runs the Keycloak container
Keycloak	                         Identity and Access Management platform
LDAP	                             Communication between Keycloak and AD
PowerShell	                         AD configuration and troubleshooting
Windows 11	                         Local lab workstation
GitHub	                             Project documentation

# 3. Project Architecture

The lab consists of a Windows Server Domain Controller running in Hyper-V and a Keycloak instance running in Docker.

Components

# 1. Active Directory Domain Controller

Hosts the AD domain.
Stores domain user accounts.
Validates user credentials.

# 2. Keycloak Server

Runs inside a Docker container.
Connects to Active Directory through LDAP.
Imports user profile information.
Provides authentication and session management.

# 3. LDAP Service Account

A dedicated Active Directory account used by Keycloak.
Allows Keycloak to connect to AD and search for users.
Authentication flow

The following sequence describes the successful login tested in this project:

A user opens the Keycloak Account Console.
The user enters their Active Directory username and password.
Keycloak identifies the user through its configured LDAP federation provider.
Keycloak validates the supplied credentials against Active Directory through LDAP.
Active Directory accepts or rejects the credentials.
When authentication succeeds, Keycloak establishes an authenticated user session.
The user gains access to the Keycloak Account Console.

LDAP user federation allows Keycloak to import AD identity information while validating LDAP passwords against the external directory

# 4. Implementation Steps


# Step 1: Prepare the Active Directory Environment

I used a Windows Server virtual machine hosted in Hyper-V as my Active Directory Domain Controller.

The server had Active Directory Domain Services installed and an existing domain configured.

Lab domain:
          C*nt****.com

The corresponding domain Distinguished Name (DN) was:

     DC=Co***so,DC=com

Verify the AD domain

On the Domain Controller, open PowerShell and run:

(Get-ADDomain).DNSRoot

To retrieve the domain Distinguished Name:

(Get-ADDomain).DistinguishedName
 
Verify the Domain Controller IP address
ipconfig

The IPv4 address is required to configure LDAP connectivity from Keycloak.

# Step 2: Install Keycloak Using Docker

I deployed Keycloak locally using Docker Desktop.

Verify Docker installation

Open PowerShell on the Windows host:

docker --version
Download the Keycloak image
docker pull quay.io/keycloak/keycloak:latest
Run Keycloak

The following is a reproducible example of the development deployment, using my lab's host port of 8081.

docker run -d `
  --name keycloak `
  -p 127.0.0.1:8081:8080 `
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin `
  -e KC_BOOTSTRAP_ADMIN_PASSWORD="<YOUR_ADMIN_PASSWORD>" `
  quay.io/keycloak/keycloak:latest start-dev

This is a template, not a record of the exact command originally executed.

Keycloak's official Docker guide documents the bootstrap administrator variables and the start-dev option.

Important: Replace the placeholder with a strong password. Development mode is intended for local testing, not production.

Verify the container
docker ps
Access Keycloak

Open:

http://localhost:8081/admin/

Sign in using the Keycloak administrator account.


# Step 3: Create a Keycloak Realm

After accessing the administration console:

Open the realm selection menu.
Select Create realm.
Enter the realm name:
Labcompany
 
Click Create.

The Labcompany realm provides a separate environment for managing identities, applications, and authentication configurations.

# Step 4: Create an LDAP Service Account in Active Directory

To allow Keycloak to communicate with Active Directory, I configured a dedicated service account.

Create the account

On Windows Server:

Open Server Manager.
Navigate to Tools >> Active Directory Users and Computers.
Expand the domain.
Open the Users container.
Right-click and select New >> User.

Create a dedicated service account, such as:

keycloak service

Configure a strong password and ensure the account is enabled.

The account should have only the permissions necessary for LDAP searches.

Verify the service account Distinguished Name

Run:

Get-ADUser -Identity "<SERVICE_ACCOUNT_LOGON_NAME>" |
Select-Object DistinguishedName

Example DN:

CN=keycloak service,CN=Users,DC=Contoso,DC=com

This Distinguished Name identifies the account that Keycloak uses when connecting to Active Directory.

# Step 5: Configure LDAP User Federation in Keycloak

In the Keycloak Administration Console:

Select the Labcompany realm.
Navigate to User federation.
Select Add LDAP provider.
Configure the LDAP connection.
LDAP connection configuration
Setting	Configuration
Vendor	Active Directory
Connection URL	ldap://<DOMAIN_CONTROLLER_IP>:389
Bind type	simple
Bind DN	Service account Distinguished Name
Bind credential	Service account password
Edit mode	READ_ONLY
Users DN	DC=Contoso,DC=com
Username LDAP attribute	sAMAccountName
RDN LDAP attribute	cn
UUID LDAP attribute	objectGUID
Search scope	Subtree
Understanding the configuration

Connection URL

Identifies the Active Directory LDAP endpoint.

Example:

ldap://<DOMAIN_CONTROLLER_IP>:389

Bind DN

Identifies the AD service account used to establish the LDAP connection.

Users DN

Defines where Keycloak searches for users within Active Directory.

DC=Contoso,DC=com

Search scope

Using Subtree allows Keycloak to search within the specified directory location and its child containers.

Edit mode: READ_ONLY

Used to keep user management under Active Directory rather than allowing Keycloak to modify directory user attributes.

Step 6: Test LDAP Connectivity and Authentication

After entering the LDAP configuration, I performed two tests.

# Test 1: LDAP Connection

Selected:

Test connection

Result: SUCCESS

Keycloak successfully established communication with the Active Directory LDAP endpoint.

# Test 2: LDAP Authentication

Selected:

Test authentication

Result: SUCCESS

Keycloak successfully authenticated to Active Directory using the configured LDAP bind credentials.

These tests confirmed that the LDAP endpoint was reachable and the service account credentials were accepted.

# Step 7: Configure User Synchronization

After validating LDAP connectivity, I configured synchronization settings.

LDAP synchronization configuration
Setting	Configuration used
Import users	Enabled
Sync Registrations	Enabled in initial screenshot
Periodic full sync	Disabled
Periodic changed users sync	Disabled
Remove invalid users during searches	Enabled in initial screenshot
Batch size	Default

The table reflects the settings initially visible during configuration, not necessarily the final saved values.

For a read-only lab, my recommended final configuration is to disable Sync Registrations so user creation remains managed through Active Directory.

Import Active Directory users
Save the LDAP provider configuration.
Locate the synchronization actions.
Select Synchronize all users.
Navigate to Users in the Keycloak Administration Console.
Verify the imported users.
Result

SUCCESS

An Active Directory user was visible within the Keycloak user management interface.

This confirmed that Keycloak could retrieve user information from Active Directory.

Step 8: Verify Active Directory Users

To validate the directory configuration, the following PowerShell command can be used on the Domain Controller:

Get-ADUser -Filter * |
Select-Object Name, SamAccountName

This provides a list of Active Directory users that can be compared with the users found in Keycloak.

During troubleshooting, I also reviewed the LDAP search base and user synchronization configuration to understand why only one user initially appeared.

Step 9: Test Login Using Active Directory Credentials

After completing LDAP federation, I tested authentication using an existing Active Directory account.

Open the Keycloak Account Console
http://localhost:8081/realms/Labcompany/account/
 
Authenticate
Open the Account Console.
Enter an existing AD username.
Enter the corresponding AD password.
Select Sign In.
Result

SUCCESS

I successfully authenticated to the Keycloak Account Console using my Active Directory credentials.

This confirmed that LDAP federation was functioning and that Keycloak could authenticate an AD user.

5. Achieved Results

The following objectives were completed successfully:

# Objective	                                    Status
Deploy Keycloak using Docker	                Completed
Configure Keycloak realm	                    Completed
Integrate Windows Server AD	                    Completed
Configure LDAP service account	                Completed
Establish LDAP connectivity	                    Completed
Validate LDAP authentication	                Completed
Import AD user information	                    Completed
Authenticate with AD credentials	            Completed
Connect external applications for SSO	        Planned
Implement OIDC authentication flows	            Planned

# Main achievement

Successfully integrated Microsoft Active Directory with Keycloak using LDAP federation, enabling authentication through Keycloak with existing AD credentials.

# 6. Technical Challenges and Troubleshooting

During implementation, I encountered several configuration points that required investigation.

Challenge 1: Identifying the LDAP server address

Problem: Determining the correct LDAP connection URL.

Resolution: Used PowerShell and Windows networking commands to identify the Domain Controller's IP address and construct the LDAP URL.

Challenge 2: Understanding Bind DN and Users DN

Problem: Understanding the difference between the service account Distinguished Name and the directory search base.

Resolution:

Bind DN identifies the service account used for LDAP authentication.
Users DN identifies the location searched for AD users.

Configured the domain search base as:

DC=Contoso,DC=com
Challenge 3: Only one user appearing in Keycloak

Problem: Initially observed only one user in the Keycloak user list.

# Investigation:

Reviewed the Active Directory user list.
Checked the LDAP search base.
Reviewed synchronization settings.
Verified the LDAP search scope.

Outcome: The LDAP configuration was confirmed to be working. No specific root cause for the initial single-user observation was established.

Challenge 4: Understanding LDAP authentication versus SSO

The project helped clarify that authenticating an AD user through Keycloak is not the same as demonstrating Single Sign-On across multiple applications.

Application-level SSO requires compatible client applications to be integrated with Keycloak, typically using OIDC or SAML.

# 7. Security Considerations

The implementation was completed in a local development lab.

For a production environment, additional security measures would be required:

Use LDAPS or StartTLS to protect LDAP communication.
Use a dedicated, least-privilege Active Directory service account.
Protect administrator and service account credentials.
Configure HTTPS for the Keycloak service.
Use a production-ready database.
Enable appropriate authentication and security event logging.
Restrict administrative access to authorized users.
Review password policies and MFA requirements.

Keycloak's production documentation recommends TLS and additional production configuration.

GitHub security note: Do not upload passwords, client secrets, access tokens, or sensitive infrastructure configuration. Redact confidential information from screenshots.

# 8. What I Learned

Through this project, I gained practical experience in:

Deploying an IAM platform using a Docker container.
Integrating Active Directory with Keycloak.
Understanding LDAP authentication.
Configuring and troubleshooting LDAP connections.
Working with Distinguished Names.
Configuring LDAP user federation and synchronization.
Understanding service accounts and directory permissions.
Testing AD-based authentication.
Understanding the differences between authentication, identity federation, and SSO.

The project strengthened my understanding of how enterprise identity directories can be integrated with modern IAM solutions.

 # 9. Future Improvements

I plan to expand the project by implementing:

Phase 2: OpenID Connect SSO
Create an OIDC client in Keycloak.
Configure a sample web application.
Implement the Authorization Code Flow.
Test authentication using an Active Directory account.
Validate the OIDC authentication response.

# Phase 3: SSO Across Multiple Applications
Integrate two sample applications with the same Keycloak realm.
Validate centralized login.
Test SSO session reuse.
Investigate logout behavior.


# Phase 4: Advanced IAM Security
Configure MFA in Keycloak.
Integrate Active Directory groups.
Implement role-based access control.
Configure LDAPS.
Review authentication logs and security events.
 
 
 # Official Documentation
Keycloak Documentation
Keycloak Docker Installation Guide
Keycloak Server Administration Guide
Keycloak OpenID Connect Guide
Microsoft Active Directory Documentation
