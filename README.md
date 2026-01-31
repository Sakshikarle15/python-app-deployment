# __Python Application Deployment using Docker__

## Project Overview
This Project demonstrates how to deploy a python application using Docker and expose it using Nginx as a reverse proxy.
The python application runs inside a docker container on port 5000, and Nginx routes traffic from port 80 to the python app.

## Technologies Used
* Python
* Docker
* Nginx
* AWS EC2 (Amazon Linux)
  
## Steps to Deploy
 ### Step1:

 * Launch an EC2 instance and connect to ssh
  
![wel](./pictures/inst.png)

 * Switch to the root user
        
        sudo -i  
      
* Install git 
  
       yum install git -y
Verify Git installation:

       git --version
### Step 2: 
* Go to ec2-user home directory
  
       cd /home/ec2-user/
* Clone the Repository

      git clone http://github.com/iamtruptimane/pythonapp.git

* Go to pythonapp
  
           cd pythonapp      

![wel](./pictures/ssh.png)

### Step 3: Ceate Dockerfile for Pythonapp

       Vim Dockerfile

![wel](./pictures/dockerfile.png)

* Save and exit
  
       :wq

### Step 4: Build Docker image

     docker build -t pythonimg .

![wel](./pictures/build.png)

 * Verify image:
   
        docker images   


* Run python application Container

      docker run -d --name pythonapp pythonimg 

* Check container
  
        docker ps -a

![wel](./pictures/run%20pyapp.png)

### Step 5: Run Nginx Container (Reverse Proxy)

      docker run -d -p 80:80 --name proxy nginx        

* verify 

      docker ps  
* Configure Nginx to Enable python port
  
       docker exec -it proxy /bin/bash

* Edit Nginx configuration file:

      vim /etc/nginx/conf.d/default.conf       
![wel](./pictures/--link%20and%20exec.png)
  Add the following configuration:

![wel](./pictures/conf.d.png)
  * Save and exit

           :wq    

 * Exit container          
 * Restart Nginx Application

        docker restart proxy
![wel](./pictures/restart%20proxy.png)

### Step 6: Access the Application

![wel](./pictures/output.png)

## Conlusion: 

In this project, a Python application was successfully containerized using Docker and deployed on an AWS EC2 instance. The application was run inside a Docker container and made accessible to users through an Nginx reverse proxy. Nginx handled incoming requests on port 80 and forwarded them to the Python application running on port 5000. This setup demonstrates a simple and effective approach to application containerization and traffic management using Docker and Nginx. The project helped in understanding Docker image creation, container networking, and reverse proxy configuration in a real-world deployment scenario.