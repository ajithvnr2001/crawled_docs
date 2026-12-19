---
url: https://developers.cloudflare.com/terraform/get-started/install-terraform/
title: Install Terraform \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.705135+00:00
---

# Install Terraform · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/get-started/install-terraform/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Get started
  4. /Install Terraform



# Install Terraform

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewMacLinuxWindowsVerify the installation

Install the latest version of the Terraform CLI from [HashiCorp's official installation guide ↗︎](https://developer.hashicorp.com/terraform/install).

## Mac
    
    
    brew tap hashicorp/tap
    brew install hashicorp/tap/terraform

## Linux

Install via your distribution's package manager:
    
    
    wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
    sudo apt update && sudo apt install terraform
    
    
    sudo yum install -y yum-utils
    sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
    sudo yum -y install terraform
    
    
    wget -O- https://rpm.releases.hashicorp.com/fedora/hashicorp.repo | sudo tee /etc/yum.repos.d/hashicorp.repo
    sudo yum list available | grep hashicorp
    sudo dnf -y install terraform
    
    
    sudo yum install -y yum-utils shadow-utils
    sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
    sudo yum install terraform
    
    
    brew tap hashicorp/tap
    brew install hashicorp/tap/terraform

## Windows

Download the binary for your system (386, AMD64, or ARM64) from [HashiCorp's installation page ↗︎](https://developer.hashicorp.com/terraform/install), unzip it, and add its folder to your `PATH`.

## Verify the installation

To confirm that Terraform is installed, run:
    
    
    terraform version

[PreviousOverview](https://developers.cloudflare.com/terraform/)[NextCreate API tokens](https://developers.cloudflare.com/terraform/get-started/create-api-tokens/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/get-started/install-terraform.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
