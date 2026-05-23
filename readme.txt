# Azure Infrastructure & Resource Lifecycle Lab

## 1. Naming Strategy
I utilized a tokenized naming convention: `[Company]-[Project]-[Environment]-[Region]-[Asset Abbreviation]`.
* Region: Central India (`inc`)
* Dev Resource Group: `gl-ship-dev-inc-rg`
* Prod Resource Group: `gl-ship-prod-inc-rg`
* Prod Virtual Machine: `glshipprodincvm1`
* Prod Storage Account: `glshipprodincst2026`

## 2. Tagging Strategy
The following tags were applied to production assets for billing allocation and automated operations:
* `environment = production` (Controls environment scoping)
* `owner = Team-Bravo` (Pinpoints team accountability)

## 3. Role-Based Access Control (RBAC) Rationale
* **App Dev Team (Team-Alpha):** Assigned **Contributor** rights on the `dev` group to allow agile testing, but assigned **Reader** rights on the `prod` group to ensure the Principle of Least Privilege (PoLP) is maintained (inspecting logs without risking accidental disruption).
* **App Ops Team (Team-Bravo):** Assigned **Contributor** rights on the `prod` group to give them full infrastructure maintenance clearance.

I ran the lifecycle deletion test to wipe out the temporaray development environment clean: az group delete --name gl-ship-dev-inc-rg --yes --no-wait