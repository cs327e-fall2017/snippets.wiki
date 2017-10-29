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


* Configure AWS CLI using your AWS access key ID and Secret Access key. [@Sean, fill your instructions here]
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR15.png?raw=true)


* Set logging options for Spark by running the command: 

`$ sudo sed -i '19s/.*/log4j.rootCategory=ERROR,console/' /etc/spark/conf.dist/log4j.properties `


* Now you are done with the setup. To disconnect from the master node, type `$ exit`

