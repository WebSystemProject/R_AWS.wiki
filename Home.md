# PhotoSite Application Running on AWS in Docker

- [Introduction](https://github.com/WebSystemProject/R_AWS/wiki#section-1-introduction)
- [Amazon Web Services S3 Bucket](https://github.com/WebSystemProject/R_AWS/wiki#Amazon-Web-Services-S3-Bucket)
- [Initializing the Ruby on Rails (RoR) Application](https://github.com/WebSystemProject/R_AWS/wiki#Follow-these-steps-to-Create-RoR-Application)
- [Running on Local Machine (RubyMine IDE)](https://github.com/WebSystemProject/R_AWS/wiki#Follow-these-steps-to-Create-RoR-Application)
- [Containerizing the Ruby on Rails Application](https://github.com/WebSystemProject/R_AWS/wiki#Containerizing-the-Ruby-on-Rails-Application)
- [Docker Image](https://github.com/WebSystemProject/R_AWS/wiki#docker-image)
- [Building Docker Image and Running on Local Machine](https://github.com/WebSystemProject/R_AWS/wiki#Building-Docker-Image-and-Running-on-Local-Machine)
- [Elastic Cloud 2 Instance Creation](https://github.com/WebSystemProject/R_AWS/wiki#Elastic-Cloud-2-Instance-Creation)
- [Deploying the Docker on Newly Created Instance](https://github.com/WebSystemProject/R_AWS/wiki#Deploying-the-Docker-on-Newly-Created-Instance)
- [Running the Docker Image on AWS EC2](https://github.com/WebSystemProject/R_AWS/wiki#aws-ec2-instance-running-photosite-access)
- [Final Application](https://github.com/WebSystemProject/R_AWS/wiki#SECTION-3-The-Application-is-running-smoothly.)
- [Project YouTube URL](https://github.com/WebSystemProject/R_AWS/wiki#section-4--youtube-url)
- [Challenge 1 Solution - Allocation of Static IP](https://github.com/WebSystemProject/R_AWS/wiki#Elastic-IP-on-EC2-Instance)
- [Image Reference](https://github.com/WebSystemProject/R_AWS/wiki#Application-Images-Reference)


## Section 1 Introduction

### Introduction 
* This Application is build on Rails Framework of Ruby Programming language. We've used the docker container to host this application on AWS EC2 (Amazon Web Services Elastic Cloud) Instance. All the images used in this project are hosted on the AWS S3 Bucket with public access. This application mainly contains two web pages (Views in Rails) which are given below :- 
1. User List
* This shows the list of users registered on the application. Their names will be href links. By clicking the link users can see the photos uploaded by specific user.
2. User Photo List
* This shows the list of photos uploaded by the user. This will have a comment section also under the images uploaded by user. In comment section there are three Values
1. User Comment 
2. User Picture
3. Comment Date

* By clicking the username (who created the comment), The photo list page will be opened for that user.

YouTube URL Link - https://www.youtube.com


GitHub Code Link - https://github.com/WebSystemProject/R_AWS


GitHub Wiki Link - https://github.com/WebSystemProject/R_AWS/wiki


### Motivation

* By following this documentation you'll learn following concepts:- 

1. Ruby on Rails Framework
2. Database Model in Rails
3. Docker Containers 
4. Hosting Docker on EC2
5. AWS S3 Bucket Configuration as well as Uploading Content
6. DockerHub Repository Commands

## Amazon Web Services S3 Bucket

### Creating and Uploading Images in AWS S3 Bucket

1. Go to AWS Console and Select S3 Bucket.
2. Now Click on Create bucket.

![Create Bucket](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(35).png)

3. Click Upload Button and Upload all the files.

![Upload Image In Bucket](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(36).png)

4. To give public access to content select image and click make public.

![Make Image Public](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(47).png)

5. Now We'll generate Bucket Policy. Select Bucket -> Permissions -> Bucket Policy -> Policy Generator

6. But before generation policy We need IAM Role created for our EC2 instance.

* Go to services -> IAM -> Roles -> Create Role

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(48).png)

* Select EC2 Services.

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(49).png)

* Then Select AmazonS3ReadOnlyAccess / AmazonS3FullAccess

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(50).png)

* Now Fill Role Name and Click Create Role

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(51).png)

* Now Go to S3 Instance and attach this IAM role to that instance. Instance -> Actions -> Security -> Modify IAM Roles

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(52).png)

* Now Click Save

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(53).png)

7. Now fill the details in following fields 

	 * Select Policy type: S3 bucket Policy.
	 * Effect: Allow
	 * Actions: GetObject
	 * Paste bucket ARN and add /* after this so the access is applied to all photos .
	 * Click Add Statement.

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(58).png)

* Click Generate Policy 

![Create New Role](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(55).png)

* Copy this JSON To Policy and Click Save.

### Follow these steps to Create RoR Application.
 *  Create a new RoR Project.
 
        New Project -> Rails -> application -> Select Rails Version. For database select postgres. Click Create.

 * Now We'll create the Controller and Views for Application
1. Photo
2. Comment
3. ListUser
 
 		Select Tools -> Run Rails Generator -> Type Controller followed by Model Names.

It will generate the model as well as the views for the application

![Create Controller](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(38).png)

![Create Controller](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(39).png)

![Create Controller](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(40).png)
 	
 * Now We'll create the Model in Database for Application

                Select Tools -> Run Rails Generator -> Type Model Names followed by Model Names.

![Create Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(59).png)

1. Usercomment
2. Userphoto
3. Userlist

Now It will generate Model Files which will be used to fetch the data from database and then render the views to the user.

Now in the models we'll define the relation between models.

1. Comments belongs to Photo as well as User

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(60).png)

2. User is parent to Comment

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(61).png)

3. Photo is parent to Comment

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(62).png)

 
* Now We'll create some migration files for our database relations.
 
 		Tools-> Run Rails Generator -> Migration File name followed by Migration. 

1. Adding Foreign Key to User Comment
2. Adding Photo to Comment
3. Adding User to Comment

This will create following migrations. 

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(63).png)

 * Now Run the migration. Run the following command: 

 		rails db:migrate

* The model and controller are generated Now We'll write Code in Views. Views are the HTML+CSS+JS which will be rendered to user in frontend.

* User List View

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(64).png)

* Photo View

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(65).png)

### Now We'll run this project on local machine.

1. Click Shift+F10 Or Run Button

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(67).png)

2. It will Start a Rails web server in the application and will be listening the incoming connection on port 3000.

![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(68).png)
![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(69).png)
![Relation Model](https://github.com/WebSystemProject/R_AWS/blob/main/ImageShot/Screenshot%20(70).png)

#### Containerizing the Ruby on Rails Application

* First, we create application on local device such as laptops/computers. Then, docker is used to create image of local Ruby on Rails application. Then, this image is used by AWS EC2 instance. 

 Docker is used to create image because it reduces the burden of installing each and every dependencies of application seperately. The image created by docker can directly be deployed by AWS EC2 instance.
 
 To create a docker image of our application we need to add the docker file and docker-compose.yml file in our local Ruby on Rails Application. Then, we need to create a repository in Docker Hub. After creating the repository, we will create a  docker image of our application. This image is used by EC2 instance.
 
 Further details about docker is given below.


## SECTION 2) Demonstration of Application working successfully deployed via Docker & runs

### Docker Image

#### Create a repository in Docker Hub

1. Click on create the repository and Enter the repository name, it's description. 
![screenshot image](screenshot/1.png)

2. After creating the repository, it will show docker push command for this repository. 
![screenshot image](screenshot/2.png)

#### Building Docker Image and Running on Local Machine

1. Add docker file in Ruby Mine IDE project of PhotoSite.
This file contains ruby version used and different SW like yarn, nodejs, bundle, gem etc installation instruction needed to create docker image.
![screenshot image](screenshot/3.png)

2. Add docker-compose.yml file in the project.
This file contanis version and rails server port information.
![screenshot image](screenshot/4.png)

3. Go to PhotoSite folder using Terminal where docker file is present and Run command

		docker build -t photosite:docker . 
to build and generate docker image with name "photosite" and TAG "docker"
 ![screenshot image](screenshot/5.png)

4. Run docker image based PhotoSite app on local laptop
using command 

		docker run -it -p 3000:3000 photosite:docker 
This will start server in listening mode.
![screenshot image](screenshot/6.png)

5. While running docker if you face error "Your Yarn packages are out of date!"
 Run 

		rm -rf node_modules/
  Then Go to step #3 and start again
		

6. Open "http://localhost:3000/user/index" PhotoSite URL in browser. This shows PhotoSite app's HOME page.
Click on index #4 and it will open new page. This will shows images, comments posted with date & time.
![screenshot image](screenshot/7.png)
![screenshot image](screenshot/8.png)
![screenshot image](screenshot/9.png)

7. Check docker images created after build using command 

		docker images
![screenshot image](screenshot/10.png)

8. Tag the docker image for upload using command 

		docker tag photosite:docker singhpayalcsu/photosite_docker 
and check the image name after tagging using command 

		docker images
![screenshot image](screenshot/11.png)

9. Upload docker image to docker hub using command 

		docker push singhpayalcsu/photosite_docker
![screenshot image](screenshot/12.png)

10. Login to Docker Hub website and check "photosite_docker" image is availabel 
![screenshot image](screenshot/13.png)

11. Click on "public view" and it shows docker image pull link


		docker pull singhpayalcsu/photosite_docker
	 		
Use this command to download docker image
![screenshot image](screenshot/14.png)


### AWS EC2 

#### Elastic Cloud 2 Instance Creation
1. Open and Login the AWS EC2 url 

		https://console.aws.amazon.com/ec2/

2. Click 

		Launch Instance

3. Select 

		Free tier only 
on Left Panel and then select 

		Ubuntu Server 20.04 LTS (HVM)
You can also select at this point "Amazon Linux 2 AMI (HVM)". After this select "64-bit (x86)" and click 

		Select

4. "Choose an Instance Type" as 

		"t2.micro" and click "Configure Instance Details"

5. Let "Configure Instance Details" be default and click 

		"Next:Add Storage"

6. Let "Add Storage" be default with 8 GB and click 

		"Next: Add Tags"

7. Let "Add Tags" be default and click 

		"Next: Configure Security Group"

8. In "Configure Security Group" page create new security group using 

		"Assign a security group" and name "Security group name:"
		Add "SSH" Type with source "Anywhere" and then click "Add Rule"
		Add "Custom TCP Rule" with source "Anywhere" and Port Range 0.
This is needed to access the PhotoSite link from anywhere once it is deployed on EC2 instance.
Then click 
		
		"Review and Launch".
![screenshot image](screenshot/15.png)

9. "Review Instance Launch" the configuration details and click 

		"Launch".
		"Create a new pair key" and add "Key pair name" as 		"photosite_docker" and Download KEY Pair file 		"photosite_docker.pem". This is "private key file" to connect to EC2 instance securely.
![screenshot image](screenshot/16.png)

10. After this click 

		"Launch Instances" 
and this launches new EC2 instance with this configuration
![screenshot image](screenshot/17.png)

11. Wait for few minutes to allow EC2 instance to move to

		"Instance state" "Running" and "Status Check" "2/2 checks passed"

12. After this select the instance and click 

		"Connect" and this open "Connect to instance" page with detailed to login EC2 instance and click "SSH Client" Tab for details to access this EC2 instance through Terminal or Putty.
![screenshot image](screenshot/18.png)

#### Deploying the Docker on Newly Created Instance

##### AWS EC2 instance deployment setup for running on "Ubuntu Server 20.04 LTS (HVM)" - 
1. Open Terminal and go to the folder where 

		"private key file" "photosite_docker.pem" is downloaded or stored. 
Then Run below command to login to EC2 instance (this command info is from above #12 "SSH Client" Tab)

		chmod 400 photosite_docker.pem
		
		ssh -i "photosite_docker.pem" ubuntu@ec2-3-224-158-141.compute-1.amazonaws.com
![screenshot image](screenshot/20.png)

2. This provides EC2 instance terminal for deployment of PhotoSite app using Docker Image.

3. Run command below command to install docker utility on EC2 instance.


		sudo apt-get update

4. Run

		sudo apt-get install     apt-transport-https     ca-certificates     curl     gnupg-agent     software-properties-common
![screenshot image](screenshot/23.png)

5. Run 

		curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

6. Run 

		sudo apt-key fingerprint 0EBFCD88

7. Run

		sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" 
   
8. Run

		sudo apt-get update

9. Run

		sudo apt-get install docker-ce docker-ce-cli containerd.io
![screenshot image](screenshot/24.png)

10. Run

		apt-cache madison docker-ce

11. Run

		sudo apt-get install docker-ce=5:20.10.3~3-0~ubuntu-focal docker-ce-cli=5:20.10.3~3-0~ubuntu-focal containerd.io
![screenshot image](screenshot/25.png)

##### AWS EC2 instance deployment setup for running on "Amazon Linux 2 AMI (HVM)" -

1. Open Terminal and go to the folder where "private key file" "photosite_docker.pem" is downloaded or stored. Then Run below command to login to EC2 instance (this command info is from above #12 "SSH Client" Tab)


		chmod 400 photosite_docker.pem
		
		ssh -i "photosite_docker.pem" ubuntu@ec2-52-23-171-145.compute-1.amazonaws.com
![screenshot image](screenshot/20.png)

2. This provides EC2 instance terminal for deployment of PhotoSite app using Docker Image.

3. Run command below command to install docker utility on EC2 instance.

4. Run

		sudo yum update -y

5. Run

		sudo yum install docker -y


##### AWS EC2 deploymnet of PhotoSite on both "Ubuntu Server 20.04 LTS (HVM)" and "Amazon Linux 2 AMI (HVM)" -

1. Once above setup for deployment done for "Ubuntu Server 20.04 LTS (HVM)" and "Amazon Linux 2 AMI (HVM)", Run below command

2. To start docker service on EC2 instance 

		sudo service docker start

3. To install and run docker image of PhotoSite 

		sudo docker run -it -p 3000:3000 singhpayalcsu/photosite_docker 
This will install PhotoSite from Docker Hub if not install and then run the PhotoSite.
This will start PhotoSite server in listening mode.
![screenshot image](screenshot/26.png)

##### AWS EC2 instance running PhotoSite Access
1. Open "http://3.224.158.141:3000/user/index" PhotoSite URL in browser. This shows PhotoSite app's HOME page.
Click on index #4 and it will open new page. This will shows images, comments posted with date & time.
![screenshot image](screenshot/27.png)
![screenshot image](screenshot/28.png)
![screenshot image](screenshot/29.png)


## SECTION 3) The Application is running smoothly.





## SECTION 4)  YouTube URL
https://www.youtube.com



## SECTION 5) Special Issue 1

#### What happens when reboot instance & what can you do?

When we reboot the instance the IP address changes.

#### Solution:


#### Elastic IP on EC2 Instance

An Elastic IP address is a public IPv4 address. With the help of Elastic IP address we can mask this failure of our instance. This can be done by remapping the address to another instance in our account. Suppose, if our instance does not have a public IP address then, we can associate Elastic IP address  with our instance in order to make it communicate with internet.

AWS impose small hourly charge if an Elastic IP address is not  associated with a running state. It also impose small hourly charge for an instance which is associated with a stopped instance. When we are running our instance we are not charged for one Elastic IP address which is associated with the instance. However, they will charge for any additional Elastic IP address associated with the instance.  


An Elastic IP address is a static IPv4 address designed for dynamic cloud computing. An Elastic IP address is allocated to EC2 instance until it is released. So, anytime EC2 instance is stop and start (until terminated), it can use same IP address for public access.

1. Select the EC2 instance and in Left side selection panel select "Elastic IPs"
![screenshot image](screenshot/32.png)

2. Select "Allocate Elastic IP address"
![screenshot image](screenshot/34.png)

3. Select "Amazon's Pool of IPv4 address" 
![screenshot image](screenshot/35.png)

4. Select "Action" drop down and click "Associate Elastic IP address"
![screenshot image](screenshot/36.png)

5. Select one of availabel "Private IP address" and check "Allow this Elastic address to be reassociated" and then click "Associate"
![screenshot image](screenshot/37.png)
![screenshot image](screenshot/38.png)

6. Check the EC2 instance's "Details" section for "Elastic IP addresses".
Also on Left side selection panel select "Elastic IPs" to see details of Elastic IP address
![screenshot image](screenshot/39.png)
![screenshot image](screenshot/40.png)

###### Application Images reference

http://unsample.net/