### Create GitHub Actions workflows to automate builds and deployments.

Automate the CI/CD pipeline to build Docker images and deploy them to Elastic Beanstalk.

1. **Create a .github/workflows Directory:**
   - Navigate to the root of your project directory.
   - Create a `.github` directory and within it, create a `workflows` directory.
  
 ```bash
   mkdir -p .github/workflows
```
**Create the GitHub Actions Workflow File:**

Create a file named deploy.yml inside the workflows directory.

```bash
touch .github/workflows/deploy.yml
```
Edit the deploy.yml File:

Open deploy.yml in a text editor and add the following configuration:

```
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Log in to Docker Hub
      uses: docker/login-action@v1
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Build and push Docker images
      run: |
        docker build -t tjesctacy/service1:latest -f service1/Dockerfile service1
        docker build -t tjesctacy/service2:latest -f service2/Dockerfile service2
        docker push tjesctacy/service1:latest
        docker push tjesctacy/service2:latest

  create_application_versions:
    needs: build
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Create application version for service1
      id: create_service1_version
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'
      run: |
        VERSION_LABEL=service1-version-$(date +%s)
        echo "SERVICE1_VERSION_LABEL=$VERSION_LABEL" >> $GITHUB_ENV
        aws elasticbeanstalk create-application-version \
          --application-name MicroservicesApp \
          --version-label $VERSION_LABEL \
          --source-bundle S3Bucket="service1zip",S3Key="service1.zip"
        echo "::set-output name=service1_version::$VERSION_LABEL"

    - name: Create application version for service2
      id: create_service2_version
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'
      run: |
        VERSION_LABEL=service2-version-$(date +%s)
        echo "SERVICE2_VERSION_LABEL=$VERSION_LABEL" >> $GITHUB_ENV
        aws elasticbeanstalk create-application-version \
          --application-name MicroservicesApp \
          --version-label $VERSION_LABEL \
          --source-bundle S3Bucket="service1zip",S3Key="service2.zip"
        echo "::set-output name=service2_version::$VERSION_LABEL"

  confirm_application_versions:
    needs: create_application_versions
    runs-on: ubuntu-latest
    outputs:
      service1_version_processed: ${{ steps.confirm_service1_version.outputs.service1_version_processed }}
      service2_version_processed: ${{ steps.confirm_service2_version.outputs.service2_version_processed }}

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Confirm application version for service1
      id: confirm_service1_version
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'
      run: |
        VERSION_LABEL=${{ needs.create_application_versions.outputs.service1_version }}
        for attempt in {1..30}; do
          STATUS=$(aws elasticbeanstalk describe-application-versions --application-name MicroservicesApp --version-labels $VERSION_LABEL --query 'ApplicationVersions[0].Status' --output text)
          echo "Attempt $attempt: Application version status for service1 is $STATUS"
          if [ "$STATUS" == "Processed" ]; then
            echo "::set-output name=service1_version_processed::true"
            break
          fi
          sleep 20
        done

    - name: Confirm application version for service2
      id: confirm_service2_version
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'
      run: |
        VERSION_LABEL=${{ needs.create_application_versions.outputs.service2_version }}
        for attempt in {1..30}; do
          STATUS=$(aws elasticbeanstalk describe-application-versions --application-name MicroservicesApp --version-labels $VERSION_LABEL --query 'ApplicationVersions[0].Status' --output text)
          echo "Attempt $attempt: Application version status for service2 is $STATUS"
          if [ "$STATUS" == "Processed" ]; then
            echo "::set-output name=service2_version_processed::true"
            break
          fi
          sleep 20
        done

  deploy:
    needs: confirm_application_versions
    runs-on: ubuntu-latest
    if: needs.confirm_application_versions.outputs.service1_version_processed == 'true' && needs.confirm_application_versions.outputs.service2_version_processed == 'true'

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Deploy service1 to Elastic Beanstalk
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'
      run: |
        aws elasticbeanstalk update-environment --application-name MicroservicesApp --environment-name MicroservicesApp-env-2 --version-label ${{ needs.create_application_versions.outputs.service1_version }}

    - name: Deploy service2 to Elastic Beanstalk
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'
      run: |
        aws elasticbeanstalk update-environment --application-name MicroservicesApp --environment-name MicroservicesApp3-env --version-label ${{ needs.create_application_versions.outputs.service2_version }}

```
**Add GitHub Secrets:**

Navigate to your GitHub repository.
Go to Settings > Secrets > New repository secret.
Add the following secrets:
DOCKER_USERNAME: Your Docker Hub username.
DOCKER_PASSWORD: Your Docker Hub password.
AWS_ACCESS_KEY_ID: Your AWS Access Key ID.
AWS_SECRET_ACCESS_KEY: Your AWS Secret Access Key.

Commit and Push Changes:
```
# Add all changes to the staging area
git add .

# Commit the changes with a message
git commit -m "Add GitHub Actions CI/CD pipeline"

# Push the changes to the remote repository
git push origin main
```
![image](https://github.com/user-attachments/assets/4e165cc0-b453-40ca-a8ea-df7877b97d12)
![image](https://github.com/user-attachments/assets/e959cc0a-f465-4c82-b5fb-24bb27e991d4)


[![Next: Step 8 - Set Up Monitoring and Logging](https://img.shields.io/badge/Next%20Step-Set%20Up%20Monitoring%20and%20Logging-blue)](https://github.com/OluwaTossin/microservices-eb-docker/wiki/Step-8:-Set-Up-Monitoring-and-Logging)