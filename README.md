# .NET Application with Azure DevSecOps Pipeline

This repository contains the source code for a .NET application with an End-to-End Azure DevSecOps pipeline. The pipeline includes Continuous Integration (CI), Continuous Deployment (CD), and Continuous Monitoring (CM) using various Azure services and tools.

## Overview of Pipeline

The pipeline consists of the following stages:

1. **CI (Continuous Integration)**
	* Azure DevOps Pipelines (or GitHub Actions)
	* .NET build and test
	* SonarQube for code quality analysis
	* Trivy for vulnerability scanning
	* OWASP Dependency Check for dependency vulnerabilities
2. **Containerization**
	* Dockerize .NET app
	* Push to Azure Container Registry (ACR)
3. **CD (Continuous Deployment)**
	* Helm for Kubernetes package management
	* Argo CD for GitOps and deployment to AKS
	* Blue-Green Deployment strategy

## Tools and Services Used

* Azure DevOps Pipelines (or GitHub Actions)
* SonarQube
* Trivy
* OWASP Dependency Check
* Azure Container Registry (ACR)
* Azure Kubernetes Service (AKS)
* Helm
* Argo CD
* Argo Rollouts (for Blue-Green Deployment)

## Prerequisites

* Azure DevOps account (or GitHub account)
* Azure subscription
* Azure Container Registry (ACR)
* Azure Kubernetes Service (AKS)
* SonarQube instance
* Trivy
* OWASP Dependency Check
* Helm
* Argo CD

## Getting Started

1. Clone this repository
2. Update the `azure-pipelines.yml` file with your Azure DevOps pipeline settings
3. Update the `helm-values.yaml` file with your AKS cluster settings
4. Push changes to your Azure DevOps Git repo (or GitHub)
5. Trigger the pipeline

## Pipeline YAML
```yml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  imageName: 'my-dotnet-app'
  containerRegistry: 'myacr.azurecr.io'
  kubernetesCluster: 'myaks-cluster'

stages:
- stage: CI
  jobs:
  - job: BuildAndTest
    steps:
    - task: DotNetCoreCLI@2
      displayName: 'Build and Test'
      inputs:
        command: 'build'
        projects: '**/*.csproj'
    - task: SonarQubePrepare@4
      displayName: 'Prepare SonarQube Analysis'
      inputs:
        SonarQube: 'my-sonarqube'
    - task: Trivy@0
      displayName: 'Trivy Vulnerability Scan'
      inputs:
        imageName: '$(imageName)'
    - task: OWASPDependencyCheck@0
      displayName: 'OWASP Dependency Check'
      inputs:
        projectName: '$(imageName)'
    - task: Docker@2
      displayName: 'Build and Push Docker Image'
      inputs:
        containerRegistry: '$(containerRegistry)'
        repository: '$(imageName)'
        command: 'buildAndPush'
        Dockerfile: '**/Dockerfile'
- stage: CD
  jobs:
  - job: DeployToAKS
    steps:
    - task: HelmDeploy@0
      displayName: 'Deploy to AKS using Helm'
      inputs:
        kubernetesServiceConnection: '$(kubernetesCluster)'
        helmVersion: '3'
        command: 'upgrade'
        chart: './helm-chart'
        releaseName: '$(imageName)'
        values: './helm-values.yaml'
    - task: ArgoCD@0
      displayName: 'Deploy to AKS using Argo CD'
      inputs:
        server: 'https://my-argocd-server.com'
        authToken: '$(System.AccessToken)'
        appName: '$(imageName)'
        project: 'default'
        repo: 'https://my-git-repo.com'
        revision: 'HEAD'
        path: './helm-chart'
