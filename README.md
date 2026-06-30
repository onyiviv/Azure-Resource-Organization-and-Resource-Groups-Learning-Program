Azure Resource Organization & Governance Framework
This repository documents the design and implementation of a scalable, secure, and well-governed cloud architecture within Microsoft Azure. It outlines the structural hierarchy, naming conventions, tagging strategies, and access control policies applied to ensure operational efficiency, cost tracking, and robust lifecycle management.

1. Azure Resource Hierarchy Architecture
To maintain effective governance, resources are organized using Azure's standard four-level management hierarchy. This structure ensures that policies, compliance guardrails, and access controls cascade down logically from top to bottom.
[ Azure Tenant ]
       │
       └── [ Management Groups ] ──> Enforces organizational policies & compliance
                 │
                 └── [ Subscriptions ] ──> Acts as the billing & scale boundary
                           │
                           └── [ Resource Groups ] ──> Logical lifecycle containers
                                     │
                                     └── [ Resources ] ──> Individual deployed assets (VMs, VNets)
   Management Groups: Target organizational alignment by grouping subscriptions together to apply high-level governance and Azure Policies globally.

Subscriptions: Act as a critical boundary for billing, resource quotas, and high-level access control.

Resource Groups: Serve as logical boundaries where resources sharing the same lifecycle are grouped together, enabling collective provisioning, monitoring, and deletion.

Resources: The individual service instances (Virtual Machines, Storage Accounts, Virtual Networks) that perform the functional workloads.
2. Resource Group Strategy
Our resource organization strategy centers around isolating workloads by Environment and Geographical Region. This ensures that development activities never interfere with production stability, minimizes accidental resource deletions, and allows for precise cost tracking.

We have provisioned four core resource groups to satisfy architecture requirements and separate environments cleanly:
Resource Group Name,Environment,Primary Region,Purpose / Workload
gl-ship-dev-eus-rg,Development,East US,"Sandbox for testing, rapid prototyping, and active feature development."
gl-ship-prod-eus-rg,Production,East US,Production environment hosting customer-facing application layers requiring high availability.
gl-ship-prod-inc-rg,Production,Central India,"Production core infrastructure, database layers, and localized application workloads."
gl-ship-shared-inc-rg,Shared Services,Central India,"Centralized networking hubs, shared storage infrastructure, and Key Vault management."
Lifecycle Management Note: Isolating the development environment into gl-ship-dev-eus-rg allows for efficient cost controls. The entire resource group can be destroyed via automation or a single Azure CLI command at the end of a sprint without impacting production assets.

3. Naming Convention Documentation
To ensure consistency, avoid configuration drift, and quickly identify asset types in logs or bills, we enforce a strict, standardized naming convention across all deployments.
The Pattern
[Company/Project]-[Environment]-[Region]-[Resource Type]

Component Breakdown
Company/Project (gl-ship): Identifies the specific enterprise project or team owner.

Environment (dev / prod / shared): Defines the operational lifecycle phase.

Region (eus / inc): Abbreviation for the deployment location (eus = East US, inc = Central India).

Resource Type Identifier: Short, standardized suffixes matching Microsoft best practices.
Resource Suffix Standards
Resource Group: -rg

Virtual Machine (Linux): -vm-lx

Virtual Network: -vnet

Storage Account: st (Note: Storage accounts omit hyphens due to global character restrictions, e.g., glshipprodincst).

4. Tagging Strategy
Tags are applied globally to all resources to enable granular cost allocation, automated operational scripts, and immediate ownership identification.
Required Tag Schema
The following metadata tags are strictly required for every resource deployed within the subscription:
Tag Key,Description,Example Values
Environment,Distinguishes the business lifecycle of the asset.,"Development, Production, Shared"
Owner,Email or ID of the team lead or engineer responsible.,Oviv / admin@ovivship.com
Project,The core code or application initiative name.,Shipment-Tracking
CostCenter,Financial code used to route monthly cloud spend invoices.,CC-ENG-402
5. Governance, Access Control (RBAC), and Best Practices
To enforce the principle of least privilege, Role-Based Access Control (RBAC) permissions are explicitly assigned at the Resource Group scope rather than subscription-wide. This prevents engineers from making accidental modifications to production environments.

Simulated Multi-Team RBAC Configuration
Development Resource Group (gl-ship-dev-eus-rg):

Assigned Group: App-Dev-Team

Role Granted: Contributor

Rationale: Developers require full rights to create, modify, and delete resources during testing cycles, but do not need permission to grant access to others (which would require the User Access Administrator role).

Production Resource Group (gl-ship-prod-inc-rg):
Assigned Group: Cloud-Ops-Team

Role Granted: Contributor

Rationale: Systems engineers manage production scaling and patches.

Assigned Group: App-Dev-Team

Role Granted: Reader

Rationale: Developers require visibility into production configurations and logs to troubleshoot bugs, but must be strictly blocked from altering live infrastructure.
Resource Locks
To prevent catastrophic human error, a CanNotDelete resource lock is applied directly to the production resource groups (gl-ship-prod-eus-rg and gl-ship-prod-inc-rg). This wrapper blocks accidental click-through deletions until an administrator explicitly releases the lock.
