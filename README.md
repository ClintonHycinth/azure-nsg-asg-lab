# Azure Lab: Filtering Network Traffic with NSGs and ASGs

## Overview

This lab demonstrates how to filter and control network traffic in Microsoft Azure using Network Security Groups (NSGs) and Application Security Groups (ASGs).

The lab focuses on applying security rules at the subnet level and using ASGs to group virtual machines by role rather than relying on IP addresses.

## Objectives

- Create a Network Security Group and security rules
- Create Application Security Groups
- Associate an NSG with a subnet
- Deploy virtual machines and associate their NICs with ASGs
- Test and validate network access

## Azure Services Used

- Azure Virtual Network
- Network Security Group (NSG)
- Application Security Group (ASG)
- Azure Virtual Machines (Windows Server)

## Outcome

- Secure RDP access is restricted to management VMs
- Web VMs only allow required traffic
- Network traffic is filtered using role-based rules
