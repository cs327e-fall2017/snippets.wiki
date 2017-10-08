# QuickSight

## What is Quicksight
[QuickSight](https://quicksight.aws/) is a business intelligence and visualization tool that is able to utilize data from other Amazon services such as RDS, Redshift, Athena, etc.

## Sign up for QuickSight
Create your QuickSight [Account](https://quicksight.aws.amazon.com/sn/console/signup).

Make sure to select **Standard Edition** before you continue.

![test](http://imgur.com/SHTYNXP.jpg)

Input your team name in **QuickSight account name**.

Choose whichever region your RDS instance is in for the **QuickSight capacity region**.

Expand your option by clicking on the arrow next to **Enable autodiscovery**.

Check only **Amazon RDS** and **IAM** and nothing else.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS1.PNG?raw=true)

Click on **Go to Amazon QuickSight** when it finishes setting up.

Go through the welcome messages and you should see something like this.

![test](http://imgur.com/T81vczZ.jpg)

## Update Security Group Rules
To allow for QuickSight to access the data in RDS, we need to adjust our security rules.

Go to your [security group](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#SecurityGroups:sort=groupId)(the one you used to manage access to your RDS instance in the previous lab) settings.

In the inbound tab, click on edit. Then click on **Add a new rule**.

![test](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS2.PNG?raw=true)

The IP depends on which region you picked.

![test](http://imgur.com/RmUkTT4.jpg)

## Create an Analysis
Click **New analysis** followed by **New data set** both on the top left corner. Then click on **RDS**

![test](http://imgur.com/peaVl7K.jpg)

Validate the connection and **create data source**. 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS3.PNG?raw=true)

Choose one of the tables to analyze.

![test](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS4.PNG?raw=true)

Select **Directly query your data** and choose **Visualize**.

![test](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS5.PNG?raw=true)

You should see something like this. Please wait for a few minutes while the graph loads.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS6.PNG?raw=true)

Play around with the visualization by selecting your columns and type of graph.

Then, choose Share on to the top right corner and then **Create dashboard**.

![test](http://imgur.com/eNzKyBE.jpg)

Name your dashboard as **xyz_lab3** replacing xyz with your team name. 

![test](http://imgur.com/hQV5wI8.jpg)

Cancel when you see the **Share Dashboard** prompt.

![test](http://imgur.com/P9XZRTg.jpg)

## Share your Analyses

Click on the user portrait on the top right and select **Manage QuickSight**.

![test](http://imgur.com/VEJdQOp.jpg)

You should see this interface.

![test](http://imgur.com/1unxlXX.jpg)

Choose **Manage Users** on the left and invite the following users. Type in the email IDs, and click on **+**.

![test](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS7.PNG?raw=true)

Finish by clicking **Invite**.


