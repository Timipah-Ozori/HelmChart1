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

