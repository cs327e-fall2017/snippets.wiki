# Introduction
Amazon EMR processes big data across a Hadoop cluster of virtual servers on Amazon Elastic Compute Cloud (EC2) and Amazon Simple Storage Service (S3). The "elastic" in EMR's name refers to its dynamic resizing ability, which allows it to ramp up or reduce resource use depending on the demand at any given time. This guide takes you through the steps of creating your first EMR cluster. It is recommended that you create the EMR cluster in the same AWS region as your Postgres RDS to avoid the data transfer charges between AWS regions. 

# Create Access Key
The access key is needed to read S3 files from Spark. 
* Sign in to the AWS Management Console and open the IAM [console](https://console.aws.amazon.com/iam/)
 In the navigation pane, choose Users.
* Choose **Admin**, and then choose the Security Credentials tab.
* Expand the Access Keys section.
* To create an access key, choose Create Access Key. Then choose Download Credentials to save the access key ID and secret access key to a CSV file on your computer. Store the file in a secure location. You will not have access to the secret access key again after this dialog box closes. After you have downloaded the CSV file, choose Close.

# Create Key Pair
The key pair is needed to connect via SSH to the EMR cluster. Note that key pairs are region specific. **You must create the Key pair in the same region as your EMR cluster.**
* Log into the AWS Console and go to the **EC2** console. 
* On left menu bar, under **Network and Security**, click on **Key Pairs**.
* Click on **Create Key Pair**. A popup will appear, enter any Key pair name and click create.
* The key file (.pem) will be created and will automatically be downloaded to your laptop. Copy this file to a safe location and make sure that it doesn't get deleted. **Do not add this file to your git repo**.  
* Open a terminal window and navigate to where you saved the key file (.pem). Set the file permissions of this file by typing the command: `chmod 400 kartik_emr.pem`, where kartik_emr.pem is the name of your .pem file. 

# Steps to create an EMR cluster on AWS
* Log in to [AWS console](https://console.aws.amazon.com). Under **services**, click on **EMR**
* Click on **Create cluster**, and then click on **Go to Advanced options**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR1.png?raw=true)
* Choose only Hadoop and Spark from the options, as shown above and click **next**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR2.png?raw=true)
* If you are working out of the Virginia region, choose **us-east-1a** from the EC2 subnet drop-down list. Do not choose **us-east-1f** since this availability zone doesn't have the m3.xlarge instance type. 
* Choose **1** master, **0** core and **0** task nodes, as shown above. If you are working from Oregon, Ohio or any AWS region that is **not** Virginia, choose **m4.xlarge** for the instance type (instead of m3.xlarge) and increase the size of the EBS volume of the master node to 100G. 
* Click **Next**. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR3.png?raw=true) 
* **Uncheck** Termination protection. Scroll down.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR4.png?raw=true) 
* Expand the **Bootstrap Actions** section. Select **Custom action** from drop-down and click **Configure and add** to add a bootstrap action. A pop up window will open.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR5.png?raw=true) 
* If you are creating an EMR cluster in the Virginia region, set the **Script location** to: **s3://cs327e-fall2017-final-project/setup.sh**. If you are creating an EMR cluster in Ohio, set the **Script location** to: **s3://cs327e-final-project-ohio/setup.sh**. Leave the **Optional arguments** field empty. Click **Add**.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR6.png?raw=true)
* Click **Next**.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR7.png?raw=true)
* Be sure to select your key pair from the drop-down list.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR8.png?raw=true)
* The EC2 **security groups** should be set to the **Default** groups for master, core & task as shown above.
* Click Create cluster. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR9.png?raw=true)
* It'll take 5-10 minutes to setup your cluster. The status of your cluster will change from Starting to Bootstrapping. And then, when the cluster is created the status will change to **Waiting**.

## Update the security groups for the master and slave nodes
* Go to the security groups section in your EC2 console.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR10.png?raw=true)

* Go to the security groups for the master node. Add an inbound rule to the EMR master security group to allow incoming SSH traffic from my IP. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR11.PNG?raw=true)

## Update Postgres RDS security group to allow inbound TCP traffic from the EMR master and slave nodes. 
* From the EMR console, click on your cluster to view the configuration details. If your RDS and EMR are located in different regions, skip to the last step of this section. 
* In the **Security and access** section, make note of the security groups for the master and slave nodes. The security groups will start with a **sg-**. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR%20security%20groups.PNG)
* From the EC2 console, find the default security group (which is the security group that your RDS instance is in) and add two new inbound rules to it: All TCP traffic coming from the EMR master node's security group and All TCP traffic coming from the EMR slave node's security group. Save these rules. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS%20security%20group%20settings.PNG)
* If your RDS and EMR are located in different regions, you won't be able to whitelist the subnets. You'll whitelist the **public IP** of your EMR master node instead. The public IP address is part of the EMR cluster's Master public DNS name. For example, the public IP of ec2-54-187-186-88.us-west-2.compute.amazonaws.com is 54.187.186.88. So, in this case, I would add a TCP inbound rule to my RDS security group, allowing traffic from 54.187.186.88 on port 5432. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS%20security%20group%20for%20EMR%20master%20from%20external%20region.PNG)