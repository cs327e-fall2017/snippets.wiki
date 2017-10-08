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

![test](http://imgur.com/WqMNY9R.jpg)

The IP depends on which region you picked.

![test](http://imgur.com/RmUkTT4.jpg)

