This page addresses common issues encountered during the deployment and operation of Lodex.

### **1\. Common Docker Issues**

**Error: Cannot connect to the Docker daemon**

* **Cause**: Docker service is not running or your user lacks permissions.  
* **Solution**: Run sudo systemctl start docker. If permissions are the issue, ensure your user is in the docker group: sudo usermod \-aG docker $USER.

**Error: Port 80/443 already in use**

* **Cause**: Another web server (like Nginx or Apache) is already running on the host.  

* **Solution**: Modify the ports mapping in your docker-compose.yml to use an available port (e.g., 8080:3000).
  
### **2\. Database Connectivity**

**Error: MongoNetworkError: failed to connect to server**

* **Solution**: Ensure the MongoDB container is healthy by running docker-compose ps. Check if the MONGO\_DATABASE\_PREFIX is consistent if you are using a shared database.
  
  ### **3\. Debugging via Logs**

If Lodex isn't behaving as expected, the logs are your best friend. Use the following commands to inspect the internal processes:

```Bash
# View real-time logs for all services

docker-compose logs -f

# View logs for the Lodex application specifically

docker-compose logs -f lodex

# View the last 100 lines of logs

docker-compose logs --tail=100
```

### **4 Pre-calculation Stuck at 50%**
If a pre-calculation process remains indefinitely stuck at 50%, it is almost certainly due to a callback communication failure.
When Lodex triggers a pre-calculation, it sends a request to an external web service. Once the service finishes processing, it attempts to "call back" to Lodex to deliver the results. If the web service cannot reach your Lodex instance—often because of firewalls, a local network restriction, or an incorrect address—the progress bar will hang at the halfway point, waiting for a response that never arrives.
To resolve this, you must adjust the PRECOMPUTED_URL environment variable in your docker-compose.yml. This variable must be set to the publicly accessible URL or the specific network address of your Lodex instance that the web service is capable of reaching.
Example Configuration:

```YAML
services:
  lodex:
    environment:
      # Ensure this URL is reachable by the external web service
      - PRECOMPUTED_URL=https://lodex.your-domain.com
```

### **4\. Frequently Asked Questions**

* **How do I reset the Super Admin password?**  
  Update the ROOT\_PASSWORD variable in your docker-compose.yml and run docker-compose up \-d to recreate the container.  
* **Where is my data stored?**  
  By default, data is stored within Docker volumes. For production, ensure you have mapped these to host directories in the volumes section of your compose file.
