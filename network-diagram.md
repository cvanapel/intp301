# Azure Container Instance Network Architecture Diagram

## High-Level Architecture Overview

```
Internet
    |
    | HTTP Traffic (port 80)
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Azure Public Cloud                      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    Resource Group                           ││
│  │                                                             ││
│  │  ┌─────────────────────────────────────────────────────────┐││
│  │  │                Public IP Address                        │││
│  │  │         acisite<unique>.region.cloudapp.azure.com       │││
│  │  │                 Dynamic Allocation                      │││
│  │  └─────────────────────────────────────────────────────────┘││
│  │                              │                              ││
│  │                              ▼                              ││
│  │  ┌─────────────────────────────────────────────────────────┐││
│  │  │              Application Gateway                        │││
│  │  │                                                         │││
│  │  │  Frontend IP: Public IP                                 │││
│  │  │  SKU: WAF_v2 (Web Application Firewall)                │││
│  │  │  Capacity: 2 instances                                  │││
│  │  │  Port: 80 (HTTP)                                        │││
│  │  │                                                         │││
│  │  │  Backend Pool:                                          │││
│  │  │  ┌─ Container Group 1 IP                               │││
│  │  │  └─ Container Group 2 IP                               │││
│  │  └─────────────────────────────────────────────────────────┘││
│  │                              │                              ││
│  │                              ▼                              ││
│  │  ┌─────────────────────────────────────────────────────────┐││
│  │  │                Virtual Network                          │││
│  │  │                  aci-vnet                               │││
│  │  │               10.0.0.0/16                               │││
│  │  │                                                         │││
│  │  │  ┌─────────────────────┐  ┌─────────────────────────────┐││
│  │  │  │   AG Subnet         │  │      ACI Subnet             │││
│  │  │  │   ag-subnet         │  │    aci-subnet               │││
│  │  │  │  10.0.1.0/24        │  │   10.0.0.0/24               │││
│  │  │  │                     │  │                             │││
│  │  │  │ ┌─────────────────┐ │  │ ┌─────────────────────────┐ │││
│  │  │  │ │ Application     │ │  │ │    Network Profile 1    │ │││
│  │  │  │ │ Gateway         │ │  │ │                         │ │││
│  │  │  │ │                 │ │  │ │ ┌─────────────────────┐ │ │││
│  │  │  │ └─────────────────┘ │  │ │ │  Container Group 1  │ │ │││
│  │  │  │                     │  │ │ │                     │ │ │││
│  │  │  └─────────────────────┘  │ │ │ Container:          │ │ │││
│  │  │                           │ │ │ ssimlik07/image     │ │ │││
│  │  │                           │ │ │ Port: 80            │ │ │││
│  │  │                           │ │ │ CPU: 1 core         │ │ │││
│  │  │                           │ │ │ RAM: 2GB            │ │ │││
│  │  │                           │ │ │ OS: Linux           │ │ │││
│  │  │                           │ │ └─────────────────────┘ │ │││
│  │  │                           │ └─────────────────────────┘ │││
│  │  │                           │                             │││
│  │  │                           │ ┌─────────────────────────┐ │││
│  │  │                           │ │    Network Profile 2    │ │││
│  │  │                           │ │                         │ │││
│  │  │                           │ │ ┌─────────────────────┐ │ │││
│  │  │                           │ │ │  Container Group 2  │ │ │││
│  │  │                           │ │ │                     │ │ │││
│  │  │                           │ │ │ Container:          │ │ │││
│  │  │                           │ │ │ aci-helloworld      │ │ │││
│  │  │                           │ │ │ Port: 80            │ │ │││
│  │  │                           │ │ │ CPU: 1 core         │ │ │││
│  │  │                           │ │ │ RAM: 2GB            │ │ │││
│  │  │                           │ │ │ OS: Linux           │ │ │││
│  │  │                           │ │ └─────────────────────┘ │ │││
│  │  │                           │ └─────────────────────────┘ │││
│  │  │                           └─────────────────────────────┘││
│  │  └─────────────────────────────────────────────────────────┘││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

## Network Flow Diagram

```
┌─────────────────┐    ┌──────────────────────────────────────┐
│    Internet     │    │            Azure Cloud              │
│     Users       │    │                                      │
└─────────────────┘    └──────────────────────────────────────┘
         │                               │
         │ 1. HTTP Request               │
         │    (port 80)                  │
         ▼                               │
┌─────────────────┐                     │
│   Public IP     │◄────────────────────┘
│   Dynamic DNS   │
│ acisite<unique> │
└─────────────────┘
         │
         │ 2. Forward to Application Gateway
         ▼
┌─────────────────┐
│ Application     │
│ Gateway         │ ── WAF Protection
│ (WAF_v2)        │ ── Load Balancing
│ Subnet:         │ ── Health Checks
│ 10.0.1.0/24     │
└─────────────────┘
         │
         │ 3. Route to Backend Pool
         ├─────────────────────┬─────────────────────┐
         ▼                     ▼                     ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Container       │    │ Container       │    │     Future      │
│ Group 1         │    │ Group 2         │    │   Containers    │
│                 │    │                 │    │   (Scalable)    │
│ ssimlik07/      │    │ aci-helloworld  │    │                 │
│ image:latest    │    │                 │    │                 │
│                 │    │                 │    │                 │
│ Private IP      │    │ Private IP      │    │                 │
│ 10.0.0.x        │    │ 10.0.0.y        │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Key Network Components

### 1. **External Access Layer**
- **Public IP**: Single entry point with dynamic DNS
- **DNS Name**: `acisite<uniquestring>.<region>.cloudapp.azure.com`

### 2. **Load Balancer Layer** 
- **Application Gateway**: WAF_v2 with 2 instances
- **Location**: AG Subnet (10.0.1.0/24)
- **Features**: 
  - Web Application Firewall protection
  - HTTP load balancing
  - Health monitoring
  - SSL termination capability

### 3. **Application Layer** 
- **ACI Subnet**: 10.0.0.0/24 (delegated to Container Instances)
- **Container Group 1**: Custom application (`ssimlik07/image:latest`)
- **Container Group 2**: Demo application (`aci-helloworld`)
- **Network Profiles**: Enable VNet integration

### 4. **Traffic Flow**
1. **Inbound**: Internet → Public IP → Application Gateway → Container Instances
2. **Load Balancing**: Application Gateway distributes requests between containers
3. **Health Checks**: Application Gateway monitors container health
4. **Failover**: Automatic routing around unhealthy containers

### 5. **Security Features**
- **Network Isolation**: Containers in private subnet
- **WAF Protection**: Built-in web application firewall
- **No Direct Internet Access**: Containers only accessible through Application Gateway

This architecture provides high availability, security, and scalability for containerized web applications.