Below are the steps to install and run the Docker Compose file on your Ubuntu Linux server:

1. Install Docker:

   First, you need to have Docker installed on your Ubuntu server. You can do this by running the following commands:

   ```
   sudo apt-get update
   sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   sudo apt-get update
   sudo apt-get install docker-ce
   ```

2. Install Docker Compose:

   After installing Docker, you can proceed to install Docker Compose using these commands:

   ```
   sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   ```

3. Create a directory for your project and navigate into it:

   ```
   mkdir scrapy-cluster && cd scrapy-cluster
   ```

4. Create a Docker Compose file:

   Inside the scrapy-cluster directory, create a new file named `docker-compose.yml` and paste the provided Compose file content into it.

5. Run Docker Compose:

   Now that you have the Docker Compose file set up, you can start all the services defined in it with this command:

   ```
   sudo docker-compose up -d
   ```

   This command will start all the containers in detached mode (running in the background).

6. Check the status of the services:

   To check if all the services are running properly, use the following command:

   ```
   sudo docker-compose ps
   ```

Now, you should have your Scrapy Cluster and ELK Stack running on your Ubuntu Linux server. Access Kibana by navigating to `http://your_server_ip:5601` in your web browser. Don't forget to import the `export.json` file into Kibana after running a few crawls.