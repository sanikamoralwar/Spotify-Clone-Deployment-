## Spotify Clone Deployment using AWS EC2 and AMI
### Introduction
This project demonstrates how to deploy a Spotify Clone static website on an Amazon EC2 instance using Apache HTTP Server (httpd). After successfully hosting the application, an Amazon Machine Image (AMI) was created from the configured EC2 instance. A new EC2 instance was then launched using this AMI, proving that the entire server configuration and application could be replicated quickly without repeating the setup process
### Architecture Overview
![](./img/spotify%20Architecture%20Diagram.png)
### Technologies Used
* Amazon Web Services (AWS)<br>
* Amazon EC2<br>
* Amazon Linux <br>
* Apache HTTP Server (httpd)<br>
* Amazon Machine Image (AMI)<br>
* HTML<br>
* CSS<br>

### Features
* Deploy a Spotify Clone website on AWS EC2<br>
* Host the application using Apache HTTP Server<br>
* Configure Apache to serve the website on Port 81<br>
* Create an Amazon Machine Image (AMI) for backup and server replication<br>
* Launch a new EC2 instance from the AMI<br>
* Verify successful deployment using the new instance's Public IP address<br>

## PART A – Spotify Clone Deployment
### 1.Launch EC2 instance

1.1 Create Amazon linux EC2 instance
![](./img/spotify.png)

1.2 Connect using SSH
![](./img/spotify%201.png)

### 2.Updating the System
sudo yum update<br>
sudo yum install httpd -y<br>
sudo systemctl start httpd<br>
sudo systemctl enable httpd<br>
sudo systemctl status httpd<br>
![](./img/spotify%202.png)

### 3.Creating the Website Directory
cd /var/www/html<br>
sudo mkdir spotify<br>
cd spotify
![](./img/spotify%203.png)

### 4.Creating Project Files 
sudo vim spotify.html<br>
sudo vim style.css<br>
![](./img/spotify%204.6.png)

4.1Configuring Apache to Use Port 81<br>
 sudo vim /etc/httpd/conf/httpd.conf<br>
* Change Listen 80 to Listen 81<br>
sudo systemctl restart httpd
![](./img/spotify%204..png)
* Edit inbound rules and add port 81

![](./img/spotify5.png)
![](./img/spotify5.5.png)

### 5.Verifying the Website
Opened the deployed Spotify Clone website in a browser using the EC2 Public IP address and Apache port 81.
![](./img/spotify%20final%20deployment.png)

## PART B – Amazon Machine Image (AMI)

### 6.Selecting the EC2 Instance
Selected the running EC2 instance and initiated the AMI creation process by navigating to Actions → Image and Templates → Create Image<br>
* AWS Console Steps<br>
EC2 Dashboard<br>
→ Instances<br>
→ Select Instance<br>
→ Actions<br>
→ Image and Templates<br>
→ Create Image
![](./img/sp%20ami%201.png)

### 7.Creating the AMI
* Entered the AMI name spotify-clone, added an optional description, and enabled the Reboot Instance option before creating the AMI.
* AWS Console Steps<br>
Image Name : spotify-clone <br>
Description : AMI for Spotify Application<br>
Click Create Image
![](./img/sp%20ami2.png)

#### 7.1 AMI Successfully Created<br>
The Amazon Machine Image was successfully created and became available in the AMIs section
![](./img/sp%20ami3.png)

### 8.Verifying the AMI
Verified that the AMI status changed to Available, confirming that it is ready to launch new EC2 instances
![](./img/sp%20ami4.png)

### 9.Launching a New Instance from the AMI
Launched a new EC2 instance using the created AMI by selecting the instance type, key pair, and security group
* AWS Console Steps
Select AMI<br>
→ Launch Instance<br>
→ Enter Instance Name<br>
→ Select t3.micro<br>
→ Choose Key Pair<br>
→ Configure Security Group<br>
→ Launch Instance
![](./img/sp%20ami5.png)

#### 9.1 New EC2 Instance Running
![](./img/sp%20ami6.png)

### 10.Updating the New System
![](./img/sp%20ami7.png)
 
### 11.Verifying the Website from the New Instance
Copied the Public IP address of the new EC2 instance and opened the Spotify Clone website in an incognito browser to verify successful deployment
![](./img/sp%20ami8.png)

### 12.Final Deployment OutputFinal Deployment Output
The Spotify Clone website was successfully deployed on the new Amazon EC2 instance launched from the Amazon Machine Image (AMI). The application was accessed using the new instance's Public IPv4 address and Apache port 81. The successful loading of the website confirms that the AMI preserved the complete server configuration, including the operating system, Apache web server, website files, and application settings
![](./img/sp%20ami%20final.png)
#
### What I Learned
This project helped me learn how to deploy a static website on AWS EC2 using the Apache HTTP Server. I gained hands-on experience with Amazon Linux, SSH, Security Groups, and configuring a web server on a custom port. I also learned how to create an Amazon Machine Image (AMI) and launch a new EC2 instance from it to quickly replicate the application and server configuration.

### Summary
In this project, I successfully deployed a Spotify Clone on an Amazon EC2 instance using Apache HTTP Server (httpd). After configuring the server and hosting the website on port 81, I created an Amazon Machine Image (AMI) and launched a new EC2 instance from it. The website was successfully accessed on the new instance, demonstrating how AMIs simplify server backup, replication, and application deployment on AWS