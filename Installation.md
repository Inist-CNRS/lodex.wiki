# **Lodex Installation Guide**

## **Overview**

The standard deployment method for Lodex is via **Docker**. While it is possible to install Lodex natively, manual configuration of its individual components is **not officially documented or supported**.  
Lodex utilizes docker-compose to orchestrate its microservices. Several Compose files are available depending on the environment (Development, Testing, or Staging). For production environments, the standard docker-compose.yml is required.

## **Quick Start**

The production stack consists of two primary containers:

1. **MongoDB**: The backend database.  
2. **Lodex**: The core application engine.

To deploy the stack, execute the following commands:

Bash
```bash
# 1. Download the production docker-compose file (Version 16.10.4)  
wget https://raw.githubusercontent.com/Inist-CNRS/lodex/refs/tags/v16.10.4/docker-compose.yml

# 2. Deploy the stack in detached mode  
docker-compose up \-d
```

## ---

**Configuration**

While Lodex runs with default settings out of the box, a **production deployment** requires specific environment variables to be tuned. These variables are defined within the docker-compose.yml file.

### **1\. Networking & Proxy Settings**

If the server is behind a corporate firewall, configure the standard outbound proxy variables:

* http\_proxy: URL for the HTTP proxy.  
* https\_proxy: URL for the HTTPS proxy.  
* no\_proxy: List of hosts that should bypass the proxy.

### **2\. Administrative Authentication**

These credentials grant "Super Admin" privileges, allowing the user to manage (create/delete) all Lodex instances.  
\[\!IMPORTANT\]  
**Security Warning:** Change these defaults immediately and ensure they are not committed to public repositories.

| Variable       | Description                         |
|:-------------- |:----------------------------------- |
| ROOT\_LOGIN    | The primary administrator username. |
| ROOT\_PASSWORD | The primary administrator password. |

### **3\. Advanced Backend Settings**

| Variable                | Description                                                                                                                    |
|:----------------------- |:------------------------------------------------------------------------------------------------------------------------------ |
| PRECOMPUTED\_URL        | The callback URL used for asynchronous pre-calculation web services. (Optional: default usually suffices).                     |
| MONGO\_DATABASE\_PREFIX | Defines a prefix for MongoDB collections. Use this if you are hosting multiple Lodex environments on a single MongoDB cluster. |

---

Would you like me to add a section on how to update Lodex to a newer version or how to view the container logs