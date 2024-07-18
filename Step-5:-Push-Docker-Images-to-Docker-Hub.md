### Step-by-Step Instructions with Your Docker Hub Username

1. **Login to Docker Hub:**

```sh
docker login
```
Enter your Docker Hub username and password when prompted.

Build Docker images:
Navigate to your project directory and run the following commands to build the Docker images:
```
docker build -t tjesctacy/service1:latest -f service1/Dockerfile service1
docker build -t tjesctacy/service2:latest -f service2/Dockerfile service2

```
![image](https://github.com/user-attachments/assets/941c3999-2470-4c62-9138-db6dcf1dd67a)
![image](https://github.com/user-attachments/assets/74447342-74a3-43eb-afb8-90896267932c)
![image](https://github.com/user-attachments/assets/77bbe520-4002-4ecd-8573-22c7bef2af7c)
![image](https://github.com/user-attachments/assets/5c83a50b-3d0b-41ff-b162-2e59364bf85e)

Push Docker images to Docker Hub:
```
docker push tjesctacy/service1:latest
docker push tjesctacy/service2:latest
```

![image](https://github.com/user-attachments/assets/6208f274-c2ed-4d7a-9970-e6852bbd8662)
![image](https://github.com/user-attachments/assets/3c9d2ea4-25ab-40dc-9632-d06f21bad4c4)


[![Next: Step 6 - Set Up AWS Elastic Beanstalk](https://img.shields.io/badge/Next%20Step-Set%20Up%20AWS%20Elastic%20Beanstalk-blue)](https://github.com/OluwaTossin/microservices-eb-docker/wiki/Step-6:-Set-Up-AWS-Elastic-Beanstalk)

---