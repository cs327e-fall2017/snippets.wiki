## For Windows users
* Follow this instructions in this [guide](https://github.com/cs327e-fall2017/snippets/wiki/Cygwin-Setup-for-Windows-Users) to install cygwin

## Steps to SSH 
* Open your terminal
* We need to set the permissions of the key file you downloaded in the first step. Copy that .pem file to your current working directory and type the following

`$ chmod 400 <key name>.pem` 
* Fill the key name with your key file name.
* Navigate to [EMR](https://us-west-2.console.aws.amazon.com/elasticmapreduce) console page. Click on your cluster name.
* Note down the **Master public DNS** from your EMR cluster management page. 
* Rest of the instructions will be present if you click on **SSH** next to the **Master public DNS**
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR12.PNG?raw=true)

## After Connecting to the cluster
* Once you've followed rest of the instructions, you should be in the AWS Client Line Interface(CLI) :
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR14.PNG?raw=true)

## Creating access keys for IAM account
* Sign in to the AWS Management Console and open the IAM [console](https://console.aws.amazon.com/iam/)

* In the navigation pane, choose Users.

* Choose **Admin**, and then choose the Security Credentials tab.

* Expand the Access Keys section and do any of the following:

** To create an access key, choose Create Access Key. Then choose Download Credentials to save the access key ID and secret access key to a CSV file on your computer. Store the file in a secure location. You will not have access to the secret access key again after this dialog box closes. After you have downloaded the CSV file, choose Close.
** Configure AWS CLI using your AWS access key ID and Secret Access key.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR15.png?raw=true)


* Set logging options for Spark by running the command: 

`$ sudo sed -i '19s/.*/log4j.rootCategory=ERROR,console/' /etc/spark/conf.dist/log4j.properties `


* Now you are done with the setup. To disconnect from the master node, type `$ exit`

