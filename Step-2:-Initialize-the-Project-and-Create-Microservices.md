## Step 2: Initialize the Project and Create Microservices

In this step, we will set up the basic structure for our microservices and create simple applications for each service using Node.js and the Express framework.

### Directory Structure

After completing this step, your project directory structure should look like this:
```
microservices-eb-docker/
├── service1/
│ └── app.js
├── service2/
│ └── app.js
└── README.md
```

### Action 1: Create Directories for Each Microservice

#### Commands:

```bash
# Navigate to the root directory of your cloned repository
cd microservices-eb-docker

# Create directories for each microservice
mkdir service1 service2
```

### A Simple Application for Each Microservice

Create app.js for service1:
Navigate to the service1 directory.
Create the app.js file and write the code for the first microservice.

```
cd service1
touch app.js
```
![image](https://github.com/user-attachments/assets/87df6066-9e87-4c0b-80cf-17e09c4a2970)

Code for service1/app.js:
```
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from Service 1');
});

const port = process.env.PORT || 3000;
app.listen(port, () => {
  console.log(`Service 1 running on port ${port}`);
});
```
![image](https://github.com/user-attachments/assets/7bf2537a-ff72-4c86-8272-b064c94c6126)

Create app.js for service2:
Navigate to the service2 directory.
Create the app.js file and write the code for the second microservice.

Code for service2/app.js:
```
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from Service 2');
});

const port = process.env.PORT || 3001;
app.listen(port, () => {
  console.log(`Service 2 running on port ${port}`);
});
```

### Final Directory Structure
After completing these actions, your directory structure should look like this:
```
microservices-eb-docker/
  ├── service1/
  │   └── app.js
  ├── service2/
  │   └── app.js
  └── README.md
```

### Testing the Setup
Commands for service1:
```
# Navigate to the service1 directory
cd service1

# Initialize npm and install express
npm init -y
npm install express
```
![image](https://github.com/user-attachments/assets/501083bc-83d9-475d-b025-865b4e278d77)

Commands for service2:
```
# Navigate to the service2 directory
cd ../service2

# Initialize npm and install express
npm init -y
npm install express
```
![image](https://github.com/user-attachments/assets/95b05e8b-2b34-49a2-8b0c-154591687ef9)


[![Next: Step 3 - Create Dockerfiles](https://img.shields.io/badge/Next%20Step-Create%20Dockerfiles-blue)](https://github.com/OluwaTossin/microservices-eb-docker/wiki/Step-3:-Create-Dockerfiles)

