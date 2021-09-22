Doc will go in starter

Where are you/what is your scenario:
- Starting from scratch (standalone mode)
- Have an EA already


# Introduction to CAF Landing Zones
[CAF Landing Zones Introduction Video](https://youtube.com) - Add a thumbnail
CAF concepts go here

## Goals
Cloud Adoption Framework for Azure Terraform landing zones is an Open Source project with the following objectives:

- Enable the community with a set of sample reusable landing zones.
- Standardize deployments using battlefield-proven components.
- Accelerate the setup of complex environments on Azure.
- Propose an enterprise-grade approach to adopting Terraform on Microsoft Azure using Cloud Adoption Framework.
- Propose a prescriptive guidance on how to enable DevOps for infrastructure as code on Microsoft Azure.
- Foster a community of Azure Terraformers using a common set of practices and sharing best practices.

## Getting Started
Now that we have a basic understanding of landing zones, let's start by deploying our own landing zones. In this tutorial, we will deploy level 0-4 landing zones, and the final deployed state will look like this: insert architecture diagram

When creating a new environment with landing zone, you will customize and deploy the levels from the level 0 up to level 4. It is important to respect that order to deploy the enterprise configuration and hierarchy as per the [following guidance](https://github.com/Azure/caf-terraform-landingzones/blob/master/documentation/code_architecture/hierarchy.md).

As you go through this guide, you may reference [this video](https://).

### Prerequisites
[Guide](https://github.com/alyssaong1/caf-terraform-landingzones/blob/master/documentation/getting_started/getting_started.md)

- Installations 
- Clone the caf-terraform-landingzones repo (ONLY this repo, assuming we merge starter into here. Otherwise will need to clone both)
- Open the repo in VSCode remote containers
- Authenticate with your Azure Subscription using Rover

Now you're ready to start deploying the demo landing zones. 
Might need to be updated soon, docker desktop is moving to paid (use docker CE instead)

### Deploy demo landing zones
Will be different based on scenario. 
[Guide](https://github.com/Azure/caf-terraform-landingzones-starter/tree/starter/configuration/demo) 

TODO: Add 1-liner on what Rover is, link to the [main rover page](https://github.com/aztfmod/rover) and [rover CLI flags](https://github.com/aztfmod/rover/blob/master/docs/USAGE.md) so that people understand what the command is. 

TODO: For each level, add a portal view or explanation of components that have been created. e.g., in level 0, we see that the storage accounts for each of the levels have been provisioned. These contain the terraform state files for each of the levels. 

TODO: Could we add 1 policy to deploy on level 1? Nothing being deployed at L1 at the moment. 

### Adding a custom resource to the landing zone
Day 2 activities (will be the same, regardless of scenario)
At some point, you will want to customize the resources deployed into your landing zone for your application. We will walk through an example of how to add a simple Azure Virtual Machine to your level 3 landing zone. The VM will be deployed into a VNET which was created in your level 2 landing zone. 

Add step by step instructions....

For a full list of resources you can deploy, please refer to [these examples](https://github.com/aztfmod/terraform-azurerm-caf/tree/master/examples) 

### Advanced topics
- [CI/CD with CAF](https://github.com/alyssaong1/caf-terraform-landingzones/tree/master/documentation#delivery-of-landing-zones) 
- Vending Machine Pattern with CAF
- [Other docs](https://github.com/alyssaong1/caf-terraform-landingzones/tree/master/documentation)

### Customizing or adding your own Terraform modules
While developing with CAF, you may find that you require some capabilities that are not yet supported by the existing CAF terraform modules. You are welcome to follow [this guide](https://github.com/aztfmod/terraform-azurerm-caf/wiki) to learn how to modify or add CAF terraform modules to support your organization's use case. 


