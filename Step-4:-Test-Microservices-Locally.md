Here we will ensure that the microservices work correctly before deploying them to the cloud.

### Build Docker Images for Each Microservice

#### Navigate to the `service1` Directory and Install Dependencies

#### Commands:

```bash
# Navigate to the service1 directory
cd service1

# Initialize npm and install express
npm init -y
npm install express
```
![image](https://github.com/user-attachments/assets/8910affb-747d-4706-aca3-ca51d7151fe2)

**Navigate to the service2 Directory and Install Dependencies:**
```
# Navigate to the service2 directory
cd ../service2

# Initialize npm and install express
npm init -y
npm install express
```
![image](https://github.com/user-attachments/assets/793e3007-0736-4c5b-97e2-6261473e05e5)

**Build Docker Images**
```
# Navigate to the service1 directory if not already there
cd ../service1

# Build Docker image for service1
docker build -t service1:local -f Dockerfile .
![image](https://github.com/user-attachments/assets/97596c0f-e138-491d-a438-2dd760ae9745)

# Navigate to the service2 directory
cd ../service2

# Build Docker image for service2
docker build -t service2:local -f Dockerfile .
```
![image](https://github.com/user-attachments/assets/0cba41d3-4b9e-4445-b8b6-8ff72df57412)

## Run the Docker Containers Locally and Test Them

**Run Docker Containers**

```
# Run Docker container for service1
docker run -d -p 3000:3000 service1:local

# Run Docker container for service2
docker run -d -p 3001:3001 service2:local
```
## Test the Services

**Test service1**
```
curl http://localhost:3000
```
![image](https://github.com/user-attachments/assets/badc3c7c-6d3a-4d17-9a84-cb1f606cb24e)
![image](https://github.com/user-attachments/assets/6d37e8e2-861c-467a-ad0b-8ff4feb497df)


**Test service2**
```
curl http://localhost:3001
```
![image](https://github.com/user-attachments/assets/79b456c2-4d03-4e8b-83f2-42555433678a)
![image](https://github.com/user-attachments/assets/fc50f209-56c0-4c74-8c44-6b13c69018f6)


[![Next: Step 5 - Push Docker Images to Docker Hub](https://img.shields.io/badge/Next%20Step-Push%20Docker%20Images%20to%20Docker%20Hub-blue)](https://github.com/OluwaTossin/microservices-eb-docker/wiki/Step-5:-Push-Docker-Images-to-Docker-Hub)

---