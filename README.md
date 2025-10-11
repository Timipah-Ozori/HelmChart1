## Project Purpose 
Deploying a web application using helm in kubernetes

## Project objectives 
1. Install Helm
2. Create a new helm chart
3. initialize a git repository
4. Push to a remote repository

## Project Requirements 
1.  Helm installation


## Steps: 

Open VScode and Run as Administrator

# 1. Install Helm using Chocolatey 

`choco install kubernetes-helm` 


![](./img/1.%20Chocolatey%20install.png)

![](./img/1.%20Chocolatey%20installl.png)

# 2. Verify Installation 

`helm version`

![](./img/2.%20Helm%20version.png)


# 3. Make a Project directory for Helm Web App

`mkdir helm-web-app`


![](./img/3.%20mkdir%20helm-web-app.png)

# 4. Create a new chart

`helm create webapp`


![](./img//4.%20Create%20helm%20and%20Git%20init.png)

# 5. Initialize a git repository, git add. and git commit

`git init`

`git add .`

`git commit -m "Initial helm web chart"`

![](./img/5.%20Git%20add%20and%20Git%20remote.png)


# 6. Push to Remote repository 

`created remote repository`

![](./img/6.%20Create%20remote%20repository.png)


![](./img/6.%20Git%20push%20and%20main.png)


#  Customize Helm Chart

1. Explore the webapp directory 


2. modify values.yaml and save changes 

![](./img/7.%20Edit%20Value%20yaml%20file.png)


3. customize templates/deployment.yaml 
Add a simple request and limit under spec.templates.spec.containers.resources


` resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "200m" `



![](./img/8.%20edit%20deployment%20yaml.png)

4. commit and push changes 

`git add .`

![](./img/9.%20git%20add.png)

`git commit -m "Customized Helm chart"`

![](./img/10.%20git%20commit.png)


`git push `

![](./img/11.%20git%20push.png)


#  Deploying your application 


1. Install helm 

`helm install my-webapp ./webapp`


![](./img/12.%20helm%20install.png)

2.  Check Deployment 

`kubectl get deployments`

![](./img/13,%20Deployment.png)

3. Visit application url 

export POD_NAME=$(kubectl get pods --namespace default -l "app.kubernetes.io/name=webapp,app.kubernetes.io/instance=my-webapp" -o jsonpath="{".items[0].metadata.name"}")

export CONTAINER_PORT=$(kubectl get pod --namespace default $POD_NAME -o jsonpath="{".spec.containers[0].ports[0].containerPort"}")

kubectl --namespace default port-forward $POD_NAME 8081:$CONTAINER_PORT
Forwarding from 127.0.0.1:8081 -> 80
Forwarding from [::1]:8081 -> 80 

![](./img/14.%20Connections.png)

4. Access application 
`Visit http://127.0.0.1:8081`

![](./img/15.%20Website%20accessed.png)

# Integrating Helm with Jenkins

1. Jenkins already installed on system


![](./img/Jenkins.png)


2. Determine Helm Binary Path


![](./img/16.%20Helm%20path.png)

3. Create a Jenkins Pipeline Job 


![](./img/Jenkins%20new%20pipeline.png)

![](./img/17.%20Trigger.png)

4. Pipeline Script 

![](./img/18.%20pipeline%20script.png)

5. Update Helm Chart and Trigger Jenkins Pipeline 

![](./img/19.%20Value%20yaml%20edit.png)

![](./img/19.%20deployment%20yaml%20new.png)

6. Commit and push changes 

![](./img/20.%20Git%20add,%20commit%20and%20push.png) 

7. Jenkins Pipeline Trigger


![](./img/21.%20build%20done%201.png)


![](./img/21.%20build%20done%202.png)


![](./img/21.%20build%20done%203.png)


!