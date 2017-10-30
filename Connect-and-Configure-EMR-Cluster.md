## For Windows users
* Follow this instructions in this [guide](https://github.com/cs327e-fall2017/snippets/wiki/Cygwin-Setup-for-Windows-Users) to install cygwin

## Steps to SSH 
* Open a terminal window
* If this is the first time that you are using the key file, you must set the file permissions for this file. Copy the .pem file to your current working directory and type the following:

`$ chmod 400 <key name>.pem` 
* Fill the key name with your key file name.
* Navigate to [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console page. Click on your cluster name.
* Note down the **Master public DNS** from your EMR cluster management page. 
* **SSH** to the master node using the command:
`ssh -i kartik_emr.pem hadoop@ec2-34-230-60-218.compute-1.amazonaws.com` where `kartik_emr.pem` is the name of your .pem file and `ec2-34-230-60-218.compute-1.amazonaws.com` is the **Master public DNS** of your EMR cluster. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR12.PNG?raw=true)
* The first time you connect, you will see the warning message "The authenticity of host... can't be established... Are you sure you want to continue connecting (yes/no)?". Type yes. 
* You will then be connected to the master node as shown below. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR13.PNG?raw=true)

## Steps to Configure EMR
* Once you've SSH in, set up the AWS command-line interface (cli) by following these steps:
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR14.png?raw=true)

* Sign in to the AWS Management Console and open the IAM [console](https://console.aws.amazon.com/iam/)

* In the navigation pane, choose Users.

* Choose **Admin**, and then choose the Security Credentials tab.

* Expand the Access Keys section.

* To create an access key, choose Create Access Key. Then choose Download Credentials to save the access key ID and secret access key to a CSV file on your computer. Store the file in a secure location. You will not have access to the secret access key again after this dialog box closes. After you have downloaded the CSV file, choose Close.

* Configure AWS CLI using your AWS access key ID and Secret Access key.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR15.png?raw=true)


* Set logging options for Spark by running the command: 

`$ sudo cp log4j.properties /etc/spark/conf.dist/log4j.properties`

* Set the RDS connection properties to your IMDB database: 
`$ nano config`

Add the username, password, RDS endpoint to the config file and save the file. 

* Now you are done with the setup and you can run your Spark program by following the steps in this [guide] (https://github.com/cs327e-fall2017/snippets/wiki/Running-Spark-Scripts).   

* To disconnect from the master node, type `$ exit`

