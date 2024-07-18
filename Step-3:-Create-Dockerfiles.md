We will define the Dockerfiles to containerize our microservices.

### Action 1: Create a Dockerfile for Each Microservice

#### Create Dockerfile for `service1`:

1. Navigate to the `service1` directory.
2. Create a Dockerfile and write the Dockerfile content for the first microservice.

```bash
# Navigate to the service1 directory
cd service1

# Create Dockerfile and open it in a text editor
touch Dockerfile
```
**Dockerfile for service1/Dockerfile:**
```
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]

```
![image](https://github.com/user-attachments/assets/e177587f-791c-4487-a739-7f426ec82026)


**Create Dockerfile for service2:**

Navigate to the service2 directory.
Create a Dockerfile and write the Dockerfile content for the second microservice.
Dockerfile for service2/Dockerfile:

```
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3001
CMD ["node", "app.js"]

```
![image](https://github.com/user-attachments/assets/fef83e58-3f3d-4e9e-a478-a40c94a7b825)

**Final Directory Structure:**
After completing these actions, your directory structure should look like this:
```
microservices-eb-docker/
  ├── service1/
  │   ├── app.js
  │   └── Dockerfile
  ├── service2/
  │   ├── app.js
  │   └── Dockerfile
  └── README.md
```
**Commit and Push Changes to GitHub**
```
# Navigate to the root directory of your project
cd ../..

# Add all changes to the staging area
git add .

# Commit the changes with a message
git commit -m "Initialized project and created microservices (Step 2). Added Dockerfiles for each microservice (Step 3)."

# Push the changes to the remote repository
git push origin main
```
![image](https://github.com/user-attachments/assets/2cea6d63-8dcb-442d-9f7d-22df85ae7783)


[![Next: Step 4 - Test Microservices Locally](https://img.shields.io/badge/Next%20Step-Test%20Microservices%20Locally-blue)](https://github.com/OluwaTossin/microservices-eb-docker/wiki/Step-4:-Test-Microservices-Locally)
