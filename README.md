**Azure Basics,azure networking,IAM and Entra ID**

**1.Azure Architecture :**

Azure Subscription = billing + RBAC boundary

Resource Group (RG) = lifecycle boundary (deploy/delete as a unit)

Region / AZ = availability and latency

✨ **MUST know terms**
Term	: Real-Life Meaning
Region	: Location of datacenter
Availability Zones :	Physically separate datacenters for HA
Resource Group : 	Folder for your resources
ARM/Bicep/Terraform :	Infrastructure as code
Azure CLI	: Your primary automation tool

**2**.**Networking basics as realife analogy**

Networking in Azure allows your resources to communicate securely with each other and the internet. Key components:

VNet: Private network in Azure.( your private neighborhood with fences)

Subnet: Division of VNet to organize resources.(streets inside the neighborhood)

NSG: Firewall rules to allow/deny traffic.(security guards at the gates)

Public IP: Reachable from internet.(home address visible to everyone)

Private IP: Internal communication.(room number inside your house)

Load Balancer: Distributes traffic to multiple servers.(traffic police directing cars to available lanes)

Firewall = allow/deny the traffic which comes for the server -(airport security scanning everything entering the city)

3****Entra ID(Identity management)****

 IAM (Identity & Access Management) — “Security Guard & Key System”
Technical Meaning

IAM is how Azure controls who can access what.

Azure uses RBAC (Role-Based Access Control) to assign permissions to users, groups, or apps.

Ensures security and governance in your cloud environment.

Real-life Analogy

Imagine the Azure city:

Users = people living/working in the city

Groups = families or teams

Roles (RBAC) = keys to specific rooms or buildings

Service Principals = robot workers with badges (for automation)

Managed Identity = automatically assigned robot badge

Security guards (IAM) make sure only authorized people enter the right areas.

Why Used

Protect sensitive resources (VMs, databases, storage).

Give only the right level of access (read, write, or full control).

Enable automation safely (DevOps pipelines, scripts).

Example

Developer needs to read a database → assign Reader role.

Pipeline needs to deploy infrastructure → use Service Principal with Contributor role.

VM needs to access Key Vault secrets → assign Managed Identity.

🧩 4.** Entra ID / Azure AD — “The ID Card Office of the City”
Technical Meaning**

Entra ID (formerly Azure AD) is Azure’s identity service:

Manages users, groups, apps, devices.

Provides authentication and single sign-on for cloud resources.

**Real-life Analogy

**Think of Entra ID as the city’s central ID card office:

Everyone needs an ID to enter buildings.

Robots and services also get special IDs (service principals).

Access is tracked, controlled, and revocable.****
_
Why Used

Authenticate users securely

Enable single sign-on (SSO) across apps

Manage permissions centrally

Integrate with IAM for RBAC

Example

Alice gets Entra ID account → can access Office 365, DevOps pipelines, and Azure Portal.

A VM has Managed Identity → automatically authenticated to Key Vault.

A Service Principal is created → used by pipeline to deploy resources without human credentials.
