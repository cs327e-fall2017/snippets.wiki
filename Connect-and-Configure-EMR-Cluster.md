## Steps to SSH 
* Open a terminal window (or a Cygwin shell if you are on Windows)
* If this is the first time that you are using the key file, you must set the file permissions for this file. Copy the .pem file to your current working directory and type the following:

`chmod 400 <key name>.pem` 
* Fill the key name with your key file name.
* Navigate to the [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console. Click on your cluster.
* Make note of the **Master public DNS** from your EMR cluster management page. 
* **SSH** to the master node by typing the following:

`ssh -i kartik_emr.pem hadoop@ec2-54-164-254-176.compute-1.amazonaws.com`, where `kartik_emr.pem` is the name of your .pem file and `ec2-54-164-254-176.compute-1.amazonaws.com` is the **Master public DNS** of your EMR cluster. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR%20master%20public%20DNS.PNG)
* The first time you connect, you will see the warning message "The authenticity of host... can't be established... Are you sure you want to continue connecting (yes/no)?". Type **yes**. 
* You will then be connected to the master node as shown below. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR13.PNG?raw=true)

## Steps to Configure EMR
* Once you've SSH'd in, set up the AWS command-line interface (cli) by following these steps:
* Type `aws configure` to configure AWS CLI using your AWS access key ID and secret access key. The default region should be set to us-east-1. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR15.png?raw=true)

* Set the logging options for Spark by typing: 
`sudo cp log4j.properties /etc/spark/conf.dist/log4j.properties`

* Edit the config file to set the RDS connection properties of your IMDB database: 
`nano config`. Add the username, password, and your RDS endpoint to the config file. Use Ctrl-O and Ctrl-X to save the file and exit the editor.  

* Now that you have completed EMR configuration, you can run the Spark job by following the steps in this [guide](https://github.com/cs327e-fall2017/snippets/wiki/Running-Spark-Scripts).   


