## Steps to SSH 
* Open a terminal window (or a Cygwin shell if you are on Windows)
* If this is the first time that you are using the key file, you must set the file permissions for this file. Copy the .pem file to your current working directory and type the following:

`$ chmod 400 <key name>.pem` 
* Fill the key name with your key file name.
* Navigate to the [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console. Click on your cluster.
* Make note of the **Master public DNS** from your EMR cluster management page. 
* **SSH** to the master node by typing the following:

`ssh -i kartik_emr.pem hadoop@ec2-34-230-60-218.compute-1.amazonaws.com`, where `kartik_emr.pem` is the name of your .pem file and `ec2-34-230-60-218.compute-1.amazonaws.com` is the **Master public DNS** of your EMR cluster. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR12.PNG?raw=true)
* The first time you connect, you will see the warning message "The authenticity of host... can't be established... Are you sure you want to continue connecting (yes/no)?". Type yes. 
* You will then be connected to the master node as shown below. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR13.PNG?raw=true)

## Steps to Configure EMR
* Once you've SSH'd in, set up the AWS command-line interface (cli) by following these steps:
* Configure AWS CLI using your AWS access key ID and Secret Access key.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR15.png?raw=true)
* If this is the first time you connect to an EMR cluster, you'll need to first generate your access keys by following these steps: 
**  Sign in to the AWS Management Console and open the IAM [console](https://console.aws.amazon.com/iam/)
 In the navigation pane, choose Users.
** Choose **Admin**, and then choose the Security Credentials tab.
** Expand the Access Keys section.
** To create an access key, choose Create Access Key. Then choose Download Credentials to save the access key ID and secret access key to a CSV file on your computer. Store the file in a secure location. You will not have access to the secret access key again after this dialog box closes. After you have downloaded the CSV file, choose Close.




* Set the logging options for Spark by running the command: 

`$ sudo cp log4j.properties /etc/spark/conf.dist/log4j.properties`

* Set the RDS connection properties to your IMDB database: 
`$ nano config`. Add the username, password, and your RDS endpoint to the config file. Use Ctrl-O and Ctrl-X to save and exit the file.  

* Now that you have completed EMR configuration, you can run the Spark job by following the steps in this [guide](https://github.com/cs327e-fall2017/snippets/wiki/Running-Spark-Scripts).   


