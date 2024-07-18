We will create a separate Elastic Beanstalk environment for each service.

1. **Go to the Elastic Beanstalk Console:**
   - Log in to the AWS Management Console.
   - Navigate to the Elastic Beanstalk service by searching for "Elastic Beanstalk" in the search bar at the top of the page.

2. **Create a New Application:**
   - In the Elastic Beanstalk console, click on the "Create Application" button.
   - Enter a name for your application (e.g., "MicroservicesApp").
   - Optionally, provide a description for the application.
   - Click on "Create" to create the application.

3. **Create an Environment for Service1:**
   - Once the application is created, click on the "Actions" button and select "Create environment."
   - Choose "Web server environment."
   - Click "Select" to choose the "Docker" platform.
   - In the "Application code" section, choose "Upload your code."
   - Click on "Local file" and upload the Docker image for service1 (ensure your Docker Desktop is running if you need to push or pull images).
   - Enter an environment name (e.g., "Service1Env").
   - Under "Environment type," select "Load balanced."
   - Click "Create environment."
![image](https://github.com/user-attachments/assets/abfbc7df-0c3c-4bce-ac6c-e666d06c8156)
![image](https://github.com/user-attachments/assets/b8826b17-fd67-401a-81d5-d5cdfbfa0e3d)
![image](https://github.com/user-attachments/assets/a3b09509-dc82-4728-8844-181097b04965)
![image](https://github.com/user-attachments/assets/87df1c24-54f4-4317-a72b-be6a85cb45b9)

4. **Repeat for Service2:**
   - Go back to the application you created.
   - Click on the "Actions" button and select "Create environment."
   - Choose "Web server environment."
   - Click "Select" to choose the "Docker" platform.
   - In the "Application code" section, choose "Upload your code."
   - Click on "Local file" and upload the Docker image for service2.
   - Enter an environment name (e.g., "Service2Env").
   - Under "Environment type," select "Load balanced."
   - Click "Create environment."
![image](https://github.com/user-attachments/assets/dd4c03d3-9a35-43cd-bda3-c3b22324c7aa)
![image](https://github.com/user-attachments/assets/b22cfd3c-0932-4384-bbe4-6582db0ab64d)

---

[![Next: Step 7 - Configure CI CD with GitHub Actions](https://img.shields.io/badge/Next%20Step-Configure%20CI%20CD%20with%20GitHub%20Actions-blue)](https://github.com/OluwaTossin/microservices-eb-docker/wiki/Step-7:-Configure-CI-CD-with-GitHub-Actions)

---