Hi, this wiki contains information on how to setup a Postgres client on your laptop(Windows and OSX) and connect to an RDS instance.

# What is PostgreSQL and pgAdmin
**PostgreSQL** is a powerful, open source object-relational database system and **pgAdmin** is a management tool for PostgreSQL.

## Installing pgadmin
* Go to pgAdmin's [Download](https://www.postgresql.org/download/) page and choose the respective operating system on your machine
* Again, choose your respective operating system and follow their instruction
* If you have issues with the installer from **EnterpriseDB**, try again later. **DO NOT** use the Graphical installer by BigSQL.

* For Mac, install [Homebrew](https://brew.sh/) by coping the below line into your terminal.
<pre> > /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" </pre>

* Update Homebrew
<pre> > brew update </pre>

* Install PostgreSQL
<pre> > brew install postgresql </pre>

* Type this to confirm that you have PostgreSQL installed. <pre> psql -V </pre>

You should see something like
<pre>
> psql -V
> psql (PostgreSQL) 9.5.4
</pre>

# What is RDS?
Amazon Relational Database Service (Amazon RDS) is a web service that makes it easier to set up, operate, and scale a relational database in the cloud. It provides cost-efficient, resizeable capacity for an industry-standard relational database and manages common database administration tasks.

## Create an RDS instance
* Login to your [AWS Management Console](console.aws.amazon.com)
* Click on Services and search for RDS
![](https://camo.githubusercontent.com/8d24ea2287985843282ba5f066d66854752535d3/687474703a2f2f692e696d6775722e636f6d2f356538366f57412e706e67)

* Choose **Instances**, followed by **Launch DB Instance**
* You should end up on this page
![](https://camo.githubusercontent.com/111ea2074e25ac0ddda8db5354a6f95d5ffa9bf7/687474703a2f2f692e696d6775722e636f6d2f364a723035306f2e706e67)

* Check the **Free tier eligible only** option on the right and select **PostgreSQL**
* Fill out the DB Details like **below** and choose Next Step. Be sure you choose the latest version of Postgres. 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS1.PNG?raw=true)
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS2.PNG?raw=true)

* Again, fill out the Advanced Details like below and choose **Launch DB Instance** 
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS3.PNG?raw=true)
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS4.PNG?raw=true)
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS5.PNG?raw=true)

* You should end up here
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS6.PNG?raw=true)

## Update Stache
**@Sean , please fill verify this**

Log in to your [Stache](https://stache.security.utexas.edu/) and update the secret to include your RDS endpoint, master username and password.

Your stache entry should now look like this

<pre>
{
  "aws-username": "shouldbeAdmin",
  "aws-password": "mypassword,
  "aws-console-link": "myconsolelink",
  "rds-endpoint-link": "myrdsendpoint",
  "rds-username": "shouldbeMaster",
  "rds-password": "myrdspassword"
}
</pre>
Make sure that you do not include the port number in your RDS endpoint.
It should look something like **pgrds.cey4jsjawtxm.us-west-2.rds.amazonaws.com**


## Update Security Settings
* Click on Instances in [RDS console](https://us-west-2.console.aws.amazon.com/rds/home)
* The status of your PostgreSQL engine should be **creating**
* Please wait a few minutes for the status to change to **available**
* Go to the [EC2 console](https://us-west-2.console.aws.amazon.com/ec2/v2/home)
* On the **left side menu**, click on **Security Groups**
* Choose the Group name: **default**. Click on **Actions** and choose **Edit inbound rules**
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS7.PNG?raw=true)

* Select **PostgreSQL** for **Type** and **My IP** for **Source**
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS8.PNG?raw=true) 
* Finish by choosing Save or Add Rule for your group partners.
* Whenever your local IP changes, you’ll need to update the inbound security group rule from the console with your new IP. Otherwise, you won’t be able to connect to your RDS instance.

## Connect to RDS
* Now that we have setup the PostgreSQL instance, we can connect to the database on your terminal.
* For Mac OSX, fill in the details for your instance. An example is given below:
<pre>
> psql \
   --host= pgrds.cngcxoxx9c37.us-west-2.rds.amazonaws.com \
   --port= 5432 \
   --username= master \
   --password \
   --dbname= imdb
</pre>
You should see something like this:
![](https://camo.githubusercontent.com/9a473bb31e224f938d2fd7ac947fec86abecff17/687474703a2f2f692e696d6775722e636f6d2f7a3932535544432e706e67)

* List all databases in the RDS instance with
<pre> imdb=> \l </pre>

* Exit the psql interactive terminal with
<pre> imdb=> \q </pre>


* For Windows, you should search for an application called **SQL Shell (psql)**.
* The terminal will ask you for 
1. Server, which is your endpoint, should look something like **pgrds.cngcxoxx9c37.us-west-2.rds.amazonaws.com**
2. Database, which should be imdb
3. Port, which should be 5432
4. Username, which should be master
5. Password, which you will enter but it will not display
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/RDS9.PNG?raw=true)

Once you have entered those details correctly and given that you have adjusted the security group, you should be able to log in.

Try the above commands to ensure you are connected.

Credits to [wolfier](https://github.com/wolfier)





