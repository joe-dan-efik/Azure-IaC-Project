# Infrastructure as Code (IaC) - Azure Deployment

## Project Overview
This repository contains an Infrastructure as Code (IaC) deployment using Azure Resource Manager (ARM) templates to provision a secure networking architecture within Microsoft Azure.

## Task Verification & Compliance
* **ARM Template Structure:** Defined inside `azuredeploy.json` using declarative JSON sections including parameters, variables, resources, and outputs.
* **Networking Infrastructure:** Configured a Virtual Network (VNet) and an integrated Subnet.
* **Security Controls:** Integrated a Network Security Group (NSG) with an explicit inbound security rule allowing traffic over port `22` (SSH).
* **Resource Dependencies:** Implemented explicit orchestration dependencies to ensure the NSG provisions before the Virtual Network applies it.

## Deployment Workflows
The following Azure CLI commands were executed directly within the system terminal to initialize, validate, and execute the deployment:

```powershell
# Authenticate session
az login

# Provision Resource Group container
az group create --name arm-vm-project-rg --location westeurope

# Execute pre-flight deployment validation
az deployment group validate --resource-group arm-vm-project-rg --template-file azuredeploy.json

# Execute live infrastructure deployment
az deployment group create --resource-group arm-vm-project-rg --template-file azuredeploy.json