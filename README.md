# Django app deploying using Kubernetes (minikube) 

# LoginForm
- Django based Application

## Step 1: Create Github Repo and Clone it your Local Machine
## Step 2: Create Dcokerfile
## Step 3: Create Image using dockerfile
```
docker build -t file_name:v1 .
```
## step 4: build container for testing image is working or not
```
docker run -t cont_name -d -p 8000:8000 img_name
```
## step 5: push the docker iamge on docker HUB
   - create repository on docker hub
   - give same name as docker repository name to local image
   ```
    docker tag img_name reopo_name
   ```
   - push on docker hub
   ```
   docker push repo_name
   ```
## Step 6: Start docker desktop 
## Step 7: start minikube in local cmd to create k8s cluster
  ```
  minikube start
  ``` 
## Step 8: Create a deployment and service file
  - run command for deployment file
  ```
  kubectl apply -f dep-file-name or path
  ```
   - run command for service file
  ```
  kubectl apply -f serv-file-name or path
  ```
## Step 9: create a tunnel in minikube for create ip address to access loadbalancer
  ```
  minikube tunnel
  ```
## Step 10: Go to browser hit this url
```
127.0.0.1:8000
```
