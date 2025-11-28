# Terraform SOE Exams

This repository contains the code and configuration for the Terraform and Ansible exams.

## Structure

### [exam01](./exam01)
Terraform configuration for Week 1 exam.
- **Technologies**: Terraform, Libvirt, Cloud-init.

### [exam02](./exam02)
Configuration for Week 2/3 exam.
- **Technologies**: Terraform, Ansible, Libvirt.

### [exam03](./exam03)
Configuration for Week 4 exam.
- **Technologies**: Terraform, Ansible, Libvirt, Authelia.

## Prerequisites

- Terraform
- Ansible
- Libvirt/KVM
- `cloud-image-utils` (for cloud-init generation if needed)

## Usage

Navigate to each directory for specific instructions. Generally, you will need to initialize terraform and apply the changes.

```bash
cd exam0X
terraform init
terraform plan
terraform apply