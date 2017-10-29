# Introduction
Amazon EMR processes big data across a Hadoop cluster of virtual servers on Amazon Elastic Compute Cloud (EC2) and Amazon Simple Storage Service (S3). The elastic in EMR's name refers to its dynamic resizing ability, which allows it to ramp up or reduce resource use depending on the demand at any given time.

# Create a key pair
* Log in to [AWS console](https://console.aws.amazon.com). Under **services**, click on **EC2**
* On left menu bar, under **Network and Security**, click on **Key Pairs**
* Click on **Create Key Pair**. A popup will appear, enter any Key pair name and click create.
* The key file(.pem) will be created and will automatically be downloaded on your laptop. **Save this carefully**

# Steps to create an EMR cluster on AWS
* Log in to [AWS console](https://console.aws.amazon.com). Under **services**, click on **EMR**
* Click on **Create cluster**, and then click on **Go to Advanced options**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR1.png?raw=true)
* Choose only Hadoop and Spark from the options, as shown above and click **next**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR2.png?raw=true)
* Choose **1** master, **0** core and **0** task nodes, as shown above and click **next**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR3.png?raw=true) 
* **Uncheck** Termination protection. Scroll down.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR4.png?raw=true) 
* Expand the **Bootstrap Actions** section. Select **Custom action** from drop-down and click **Configure and add** to add a bootstrap action. A pop up window will open.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR5.png?raw=true) 
* Set the **Script location** to: s3://cs327e-fall2017-final-project/setup.sh . Leave the **Optional arguments** field empty. Click **Add**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR6.png?raw=true)
* Now click **next**

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR7.png?raw=true)
* Be sure to select a valid EC2 key pair.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR8.png?raw=true)
* The EC2 **security groups** should be set to the **Default** groups for master, core & task as shown above.
* Click Create cluster. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR9.png?raw=true)
* It'll take 5-10 minutes to setup your cluster. The status of your cluster will change from Starting to Bootstrapping. And then, when the cluster is created the status will change to **Waiting**.

## Managing the security groups for the master and slave nodes
* Go to the security groups section in your EC2 console.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR10.png?raw=true)

* Go to the security groups for the master node. Add an inbound rule to the EMR master security group to allow incoming SSH traffic from my IP. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR11.PNG?raw=true)

## SSH into the master node
### For MAC/Linux users
* Open your terminal
* We need to set the permissions of the key file you downloaded in the first step. Copy that .pem file to your current working directory and type the following

`$ chmod 400 <key name>.pem` 
* Fill the key name with your key file name.
* Navigate to [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console page. Click on your cluster name.
* Note down the **Master public DNS** from your EMR cluster management page. 
* Rest of the instructions will be present if you click on **SSH** next to the **Master public DNS**
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR12.PNG?raw=true)

## For windows user
* Navigate to [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console page. Click on your cluster name.
* Note down the **Master public DNS** from your EMR cluster management page. 
* Download putty.exe and puttygen.exe to your computer from this [link](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* Open puttygen.exe and click on conversions -> Import key. Then upload the .pem key file.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR13.PNG?raw=true)
* Click on **Save private key**. It will be in a .ppk format
* Rest of the instructions will be present if you click on **SSH** next to the **Master public DNS**
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR12.PNG?raw=true)


