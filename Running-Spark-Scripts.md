There are two methods of running pyspark commands on EMR. The first is to use the interactive pyspark shell. Type `pyspark` on the EMR master node and this will take you to the pyspark shell. From there you can run some RDD operations (e.g. map, reduce, etc.). This method is really useful when you are just trying to understand how an RDD operation works. 

The second method is to run a standalone Spark job. This requires a PySpark script and it's the method we are using for running the movielens_ratings.py script in Milestone 1. Follow the steps below to transfer the movielens_ratings.py file from your laptop to the EMR master node and run it as a standalone Spark job.  
 
# Transfer your script onto the master node with SCP
* Go to the EMR console and make note of the **Master public DNS endpoint** for your EMR cluster
* Open a new terminal window
* Navigate to the directory where the movielens_ratings.py script is present using the **cd** command
* Transfer the movielens_ratings.py file to the EMR master node by typing the command: 

`scp -i kartik_emr.pem movielens_ratings.py hadoop@ec2-34-230-60-218.compute-1.amazonaws.com:/home/hadoop`, where `kartik_emr.pem` is the name of your pem file and `ec2-34-230-60-218.compute-1.amazonaws.com` is the Master public DNS endpoint of your EMR cluster. 

# Running the script 
* Go back to the ssh session (or start a new SSH session) and run the **ls** command to see your script
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR17.PNG?raw=true)

* Run the Spark job using the following command:
`spark-submit --master local[*] movielens_ratings.py`, where `movielens_ratings.py` is the name of the PySpark script. 

* The job will run for a few minutes and should produce some output. 

* Once you are done, always **terminate** your EMR cluster. If you forget to terminate it, you will get charged for the EMR resources even if they not in use. EMR is not covered by the free tier and a single node cluster costs $245 per month. Follow the steps in this [guide](https://github.com/cs327e-fall2017/snippets/wiki/Terminating-EMR-cluster) to terminate your cluster after use. 