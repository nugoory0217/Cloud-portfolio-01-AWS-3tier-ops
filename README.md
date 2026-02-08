# AWS 3-Tier Operation-Focused Architecture

## Overview

This project demonstrates an operation-focused AWS 3-tier architecture.
The goal is not just deployment, but stable operation, monitoring, and failure recovery.

## Target Role

- Cloud Engineer
- Infrastructure Engineer (AWS)

## Architecture Summary

- Region: ap-northeast-2 (Seoul)
- VPC with public/private subnets
- ALB for traffic distribution
- EC2 for Web/App layers
- RDS for database
- Bastion host for administration
- Infrastructure as Code using Terraform

## Why This Project

Most cloud portfolios focus on "deployment".
This project focuses on:

- Failure scenarios
- Operational access control
- Monitoring and recovery

## Planned Failure Scenarios

1. EC2 instance termination
2. Availability Zone outage
3. Database failover

## Repository Structure (Planned)
