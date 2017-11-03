## Steps to SSH 
* Navigate to the [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console. Click on your cluster.
* Make note of the **Master public DNS** from your EMR cluster management page. 
* Open a terminal window (or a Cygwin shell if you are on Windows)
* **SSH** to the master node by typing the following:

`ssh -i kartik_emr.pem hadoop@ec2-54-164-254-176.compute-1.amazonaws.com`, where `kartik_emr.pem` is the name of your .pem file and `ec2-54-164-254-176.compute-1.amazonaws.com` is the **Master public DNS** of your EMR cluster. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR%20master%20public%20DNS.PNG)
* The first time you connect, you will see the warning message "The authenticity of host... can't be established... Are you sure you want to continue connecting (yes/no)?". Type **yes**. 
* You will then be connected to the master node as shown below: 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR13.PNG?raw=true)

## Steps to Configure EMR
* Once connected to the master node over SSH, set the Spark logging options by typing: 
`sudo cp log4j.properties /etc/spark/conf.dist/log4j.properties`

* Set the AWS command-line interface (cli) by following these steps:
* Type `aws configure` to configure AWS CLI and enter your AWS access key ID and secret access key when prompted. Those values are hidden in the screenshot for security reasons. The default region should be set to **us-east-1** even if your EMR is not in Virginia. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/aws_configure.PNG?raw=true)
* Edit the **config** file in the local directory to set the RDS connection properties for your IMDB database: 
`nano config`. Enter your RDS username (i.e. master), password, and endpoint in the appropriate fields of the config file. Use Ctrl-O and Ctrl-X to save the file and exit the nano editor.  

* Now that the EMR configuration is done, you can run your Spark job by following the steps in this [guide](https://github.com/cs327e-fall2017/snippets/wiki/Running-Spark-Scripts).   


