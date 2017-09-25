Hi, this wiki contains information on how to setup a Postgres client on your laptop(Windows and OSX) and connect to an RDS instance.

# What is PostgreSQL and pgAdmin
**PostgreSQL** is a powerful, open source object-relational database system and **pgAdmin** is a management tool for PostgreSQL.

## Installing pgadmin
* Go to pgAdmin's [Download]{https://www.postgresql.org/download/} page and choose the respective operating system on your machine
* Again, choose your respective operating system and follow their instruction
* If you have issues with the installer from **EnterpriseDB**, try again later. **DO NOT** use the Graphical installer by BigSQL.

* For Mac, install [Homebrew]{https://brew.sh/} by coping the below line into your terminal.
<pre> > /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" </pre>

* Update Homebrew
<pre> > brew update </pre>

* Install PostgreSQL
<pre> > brew install postgresql </pre>

* Type <pre> psql -V </pre> to confirm that you have PostgreSQL installed.
You should see something like
<pre>
> psql -V
> psql (PostgreSQL) 9.5.4
</pre>

# What is RDS?
Amazon Relational Database Service (Amazon RDS) is a web service that makes it easier to set up, operate, and scale a relational database in the cloud. It provides cost-efficient, resizeable capacity for an industry-standard relational database and manages common database administration tasks.

## Create an RDS instance
* Login to your [AWS Management Console]{console.aws.amazon.com}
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

