# Sprint Work 

### Environment for demo setup:
- DevOps Project (Separate project within same org)
- Pipelines Agents and Service Connection
- Azure Cloud for troubleshooting: Sandbox (AKS and Bastion Access) 
_AKS Login Requirement: AAD(admin group membership) and RBAC(role)_

## Sprint 1

	1. Get app flow - get a demo of actual flow starting from git push to Kubernetes deployment with the help of a SPOC from Daimler. (3 days + 1 day)

		a. CI
			i. Trigger
			ii. Build tools and process (Docker, Helm etc..)
			iii. Build Agents/Runner
			iv. Pipelines/platform (Azure DevOps Pipeline)
			v. Package and Push (image, chart, as OCI to ACR)
		b. CD
			i. Package collection/Version for release: 4 core services, mvn (3.0.11) - trigger/version sync
			ii. Properties as key-vault key-values per environment
			iii. Release specific properties
			iv. Deployment strategy:
				1) Blue-Green(Ingress switch/Label switch workarounds - no direct support in k8s)
				2) Canary (Supported via helm)
				3) Rolling Update: Max Surge, Unavailability and pod disruption budget(number of healthy pods which have to exist at any given moment)
		c. Expectations
			i. Platform recommendation
			ii. Improvements in pipeline
			iii. Concepts explanation and how it fits into bigger picture for the project (What, Why, How)
	2. Pipeline - Study all stages in pipelines including CI and CD and suggest if needed to include GitHub actions + azure pipelines. ( 4 days + 2 days)
		a. Infra pipeline review and deploy a new environment within Sandbox subscription

## Sprint 2
	Infra & Terraform - study azure infra and the terraform scripts. suggest improvements in infra wherever required. Modularize terraform scripts if needed.

## Sprint 3
	Monitoring - study existing opensource grafana and prometheus setup in kubernetes. Also, review Azure Monitor and app insights
	DR and HA – multiple zone availability check and multi region infra for DR (if needed) in future scope. Can be implemented in 4th sprint.

## Sprint 4
	Best practices – Recommended industry standards

## Sprint 5
	Documentation – planned for the last sprint.
