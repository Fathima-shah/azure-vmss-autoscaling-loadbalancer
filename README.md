# Azure Virtual Machine Scale Set (VMSS) with Autoscaling & Load Balancer

This project demonstrates how to deploy an **Azure Virtual Machine Scale Set (VMSS)** with **autoscaling rules based on CPU utilization**, integrated with an **Azure Load Balancer** to distribute incoming traffic efficiently.

---

## Project Overview

This implementation focuses on:

- Deploying a Virtual Machine Scale Set with multiple instances  
- Automatically scaling in and out based on CPU usage  
- Distributing traffic evenly using an Azure Load Balancer  
- Improving availability, performance, and scalability of applications  

---

## Tools & Services Used

- Azure Virtual Machine Scale Sets (VMSS)
- Azure Load Balancer
- Azure Virtual Network & Subnets
- Azure Autoscaling Rules
- Azure Resource Groups

---

## 1. Create a Resource Group

- Opened **Azure Portal**
- Searched for **Resource Groups → Create**
- Entered **Resource Group Name:** `rg`
- Completed using **Review + Create**

---

## 2. Create Virtual Machine Scale Set

- Navigated to **Virtual Machine Scale Sets → Create**
- Configured:
  - **Resource Group:** `rg`
  - **Region:** Selected region
  - **VMSS Name:** `vmset`
  - **Orchestration Mode:** Uniform
  - Selected OS image and VM size
  - Entered username and password

### Instance Configuration
- **Initial Instance Count:** 2
- **SKU Size:** Standard

---

## 3. Networking & Load Balancer Configuration

- Created a new **Virtual Network and Subnet** (or selected existing)
- Enabled **Public IP** (Create new)
- Selected **Azure Load Balancer**
- Created a new load balancer and provided a name
- Integrated VMSS instances with the load balancer for traffic distribution

---

## 4. Configure Autoscaling Rules

- Navigated to the **Scaling** tab
- Enabled **Autoscaling**
- Set instance limits:
  - **Minimum:** 2
  - **Maximum:** 5
  - **Default:** 2

### Scale-Out Rule
- Metric: **CPU Percentage**
- Condition: **Greater than 75%**
- Duration: **5 minutes**
- Action: **Increase instance count by 1**

### Scale-In Rule
- Metric: **CPU Percentage**
- Condition: **Less than 25%**
- Duration: **5 minutes**
- Action: **Decrease instance count by 1**

- Completed setup using **Review + Create**

---

## Project Screenshots

### Resource Group Creation  

### VM Scale Set Deployment  

### Load Balancer Configuration  

### Autoscaling Rules  
---

## Skills Gained

- Deploying and managing Azure VM Scale Sets  
- Configuring autoscaling based on performance metrics  
- Integrating VMSS with Azure Load Balancer  
- Designing scalable and highly available cloud solutions  
- Understanding real-world cloud elasticity concepts  

---

##  Status

Completed — **VM Scale Set with Autoscaling Successfully Deployed**
