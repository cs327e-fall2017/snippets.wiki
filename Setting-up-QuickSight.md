# QuickSight

## What is Quicksight
[QuickSight](https://quicksight.aws/) is a business intelligence and visualization tool that is able to utilize data from other Amazon services such as RDS, Redshift, Athena, etc.

## Sign up for QuickSight
Create your QuickSight [Account](https://quicksight.aws.amazon.com/sn/console/signup).

Make sure to select **Standard Edition** before you continue.

![test](http://imgur.com/SHTYNXP.jpg)

Input your team name in **QuickSight account name**. If your team name has an underscore character in its name, use a dash "-" instead of an underscore "_" character. Also, note that QuickSight account names must be globally unique. Therefore, you and your partner won't be able to both sign up with the same account name. One of you should add a short suffix to the name to make it unique. 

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

![test](https://github.com/cs327e-fall2017/snippets/blob/master/Images/QS8.PNG?raw=true)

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

## Share your Analyses

Click on the user portrait on the top right and select **Manage QuickSight**.

![test](http://imgur.com/VEJdQOp.jpg)

You should see this screen.

![test](http://imgur.com/1unxlXX.jpg)

Click on **invite users** and then type in the IAM admin username - should be admin. Type in your email address, and click invite.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/invite_users_to_this_account.JPG?raw=true)

Go back to the Analysis and click on **share** from the top right hand-side and then select **Create Dashboard**. Enter a name for your Dashboard and click **Create dashboard**. You should then see a Share Dashboard window:

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/create_dashboard.JPG?raw=true)

Enter admin or your email address in the text box.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/share_dashboard.JPG?raw=true)

Click **Share**

