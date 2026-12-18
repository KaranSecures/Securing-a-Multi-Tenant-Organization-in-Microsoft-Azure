# Securing-a-MultiRG-SingleTenant-Organization-in-Microsoft-Azure
A security-focused Microsoft Azure project implementing identity isolation, least-privilege access, governance, network segmentation, and cross-organizational traffic restrictions for two simulated organizations within a shared Azure environment.

# Project Overview

Cloud environments hosting multiple organizations or business units require strong isolation at the identity, authorization, governance, and network layers.

This project demonstrates the design and implementation of a simulated multi-tenant Azure security architecture for two independent organizations:

Organization A
Organization B

The environment was implemented within a shared Azure subscription using separate Azure Resource Groups, Microsoft Entra ID security groups, scoped Azure RBAC assignments, Azure Policy, dedicated Virtual Networks, subnets, and Network Security Groups.

# Important note:

This project simulates multi-tenancy within a single Azure subscription. It does not create two independent Microsoft Entra tenants. The implementation demonstrates the security principles and isolation mechanisms applicable to multi-organizational cloud environments while operating within the constraints of an Azure for Students subscription.

# Project Objectives

The project was designed around the following security objectives:

1 Establish separate management boundaries for each organization.

2 Implement logical identity separation using Microsoft Entra ID groups.

3 Apply least-privilege authorization using Azure RBAC.

4 Prevent Organization A administrators from managing Organization B resources.

5 Prevent Organization B administrators from managing Organization A resources.

6 Enforce security and governance requirements using Azure Policy.

7 Implement independent virtual network segmentation for each organization.

8 Restrict unnecessary cross-organizational network communication using NSGs.

9 Reduce unnecessary public exposure of Azure resources.

10 Demonstrate a defense-in-depth approach to cloud security.


# Phase one : Resource Group Isolation

The first security boundary was established using separate Azure Resource Groups.

Organization A

Resource Group: OrgA-RG

Region: Central India

Organization B

Resource Group: OrgB-RG

Region: Central India

Each organization's resources are placed inside its respective resource group.

<img width="499" height="274" alt="1787133915609" src="https://github.com/user-attachments/assets/d826f8b5-6451-4c7e-994c-f43da561a136" />


# Phase two : Microsoft Entra ID Groups

Microsoft Entra ID is used as the identity layer for organizational administration.

Two security groups were created:

Microsoft Entra ID

│

├── OrgA-Admins

│

└── OrgB-Admins

OrgA-Admins

Contains administrative users belonging to Organization A.

OrgB-Admins

Contains administrative users belonging to Organization B.

The use of groups provides centralized and scalable identity management rather than assigning permissions individually to every user.

Security Objective

Identity membership determines which organizational administrative boundary a user belongs to.

User

 │
 ▼
 
Entra ID Group

 │
 ▼

RBAC Assignment

 │
 ▼

Authorized Resource Scope

This creates a clear relationship between:

Identity → Group → Role → Resource Scope

<img width="511" height="272" alt="1787133915605" src="https://github.com/user-attachments/assets/1a42755c-c175-45d0-9e10-2d5b5ca87e0e" />


# Phase three : Azure RBAC

Azure Role-Based Access Control provides the authorization layer.

The Contributor role was assigned at the Resource Group scope.

Organization A
OrgA-Admins

     │
     ▼
Contributor

     │
     ▼
OrgA-RG

Organization B

OrgB-Admins

     │
     ▼
Contributor

     │
     ▼
OrgB-RG


This produces the following logical authorization model:

Identity Group	Role	Scope

OrgA-Admins	Contributor	OrgA-RG

OrgB-Admins	Contributor	OrgB-RG

Expected Security Boundary

OrgA-Admins ────────► OrgA-RG

       │     
       └──────X─────► OrgB-RG

OrgB-Admins ────────► OrgB-RG

       │
       └──────X─────► OrgA-RG

The purpose is to prevent organizational administrators from receiving management permissions over resources belonging to the other organization.

Why RBAC?

RBAC implements authorization.

Microsoft Entra ID establishes identity, while Azure RBAC determines what that identity is authorized to perform within a specified Azure scope.

<img width="510" height="273" alt="1787133915599" src="https://github.com/user-attachments/assets/b45a4e4b-b534-4e3d-bd3c-fd87dc0222e5" />


# Phase four : Cross-Tenant Access — Future Extension

True tenant-to-tenant isolation was not implemented because this project operates within a single Azure subscription and tenant.

However, the architecture was designed with future multi-tenant expansion in mind.

If independent Microsoft Entra tenants are introduced later, Microsoft Entra cross-tenant access settings can be configured to control inbound and outbound collaboration between the tenants.

The intended security posture would be:

Tenant A  ◄────── BLOCK ──────► Tenant B

with explicit trust relationships introduced only where required.

This is documented as a future extension rather than claiming that cross-tenant isolation was implemented in the current environment.

<img width="508" height="258" alt="1787133915595" src="https://github.com/user-attachments/assets/d23a5706-6e5e-4137-a9bc-86611d5356cf" />


# Phase five : Azure Policy

Azure Policy was introduced as the governance layer.

A policy assignment such as:

Deny public IP addresses

can be assigned at the Resource Group scope for both organizations.

                 Azure Policy
                      │
          ┌───────────┴───────────┐
          │                       │
       OrgA-RG                  OrgB-RG
          │                       │
    Policy Assignment       Policy Assignment
          │                       │
    Public IP Control       Public IP Control
    
Security Objective

The purpose of this control is to prevent insecure resource configurations that unnecessarily expose workloads to the public internet.

This supports the principle:

Prevent insecure configurations before they become security incidents.

<img width="508" height="258" alt="_storage_emulated_0_Android_data_com miui gallery_cache_SecurityShare_1787133915592" src="https://github.com/user-attachments/assets/68cf7d0d-c336-40a7-aa81-93ed6ab3c2f4" />


# Phase six : Virtual Network Segmentation

Each organization receives an independent Virtual Network.

***Organization A***

VNet Name: OrgA-VNet

Address Space: 10.0.0.0/16

Subnet: OrgA-Subnet

Subnet CIDR: 10.0.1.0/24

***Organization B***

VNet Name: OrgB-VNet

Address Space: 10.1.0.0/16

The resulting architecture is:

             Organization A
                  │
             OrgA-VNet
             10.0.0.0/16
                  │
            10.0.1.0/24
                  │
             OrgA-Subnet


             Organization B
                  │
             OrgB-VNet
             10.1.0.0/16

The use of independent VNets establishes a stronger network boundary than simply placing workloads into separate subnets within the same VNet.

Security Objective

The network architecture reduces the likelihood of unrestricted lateral movement between organizational workloads.

Security principle: Segment networks according to trust boundaries.

<img width="513" height="257" alt="1787133915588" src="https://github.com/user-attachments/assets/32026237-dd0c-42d7-8f2b-e917fd904bde" />



# Phase seven : Network Security Groups

Network Security Groups provide traffic filtering at the subnet and network-interface level.

Two NSGs were created:

OrgA-NSG

OrgB-NSG

***Organization A NSG***

Administrative access such as RDP/SSH is restricted to the approved Organization A administrator source IP.

Conceptually:

Approved Org A Admin IP

          │
          ▼
      OrgA-NSG
      
          │
          ▼
     OrgA Resources

Unauthorized sources are not permitted to directly access administrative services.

***Organization B NSG***

The same security principle is applied to Organization B.

Approved Org B Admin IP

          │
          ▼
      OrgB-NSG
          │
          ▼
     OrgB Resources


<img width="497" height="261" alt="1787133915584" src="https://github.com/user-attachments/assets/6c5dff7f-9c4e-4821-9ffc-fa5ca2a48090" />


# Phase eight : Optional Azure Firewall Layer

Azure Firewall can be introduced as an additional network security layer.

Conceptually:

                 Internet
                    │
                    ▼
              Azure Firewall
                    │
          ┌─────────┴─────────┐
          │                   │
       Org A VNet          Org B VNet

The firewall can be used to implement centralized traffic inspection and controlled outbound access.

Possible use cases include:

Restricting outbound internet access
Allowing only approved destinations
Network traffic logging
Centralized firewall policy management
Additional east-west traffic control

Implementation status: Optional enhancement. It should only be represented as deployed if the firewall has actually been created and configured in the environment.

<img width="497" height="261" alt="1787133915584" src="https://github.com/user-attachments/assets/c6ac2379-6c02-4a88-adc2-4d6d229f5280" />


# Future Enhancements

The project can be extended into a more production-oriented cloud security architecture through:

Separate Azure subscriptions for each organization
Separate Microsoft Entra tenants
Azure Management Groups
Azure Landing Zones
Azure Firewall
Azure Private Endpoints
Azure Private DNS
Microsoft Defender for Cloud
Microsoft Sentinel
Microsoft Entra Privileged Identity Management (PIM)
Managed identities
Centralized Log Analytics
Automated policy remediation
Infrastructure as Code using Terraform or Bicep
Automated security validation
Centralized SIEM integration

These enhancements would move the project from a student-level simulated multi-organizational environment toward a more comprehensive enterprise cloud security architecture.

# THANK YOU
