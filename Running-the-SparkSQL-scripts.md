# Transfer your script onto the master node using SCP
## Windows users
* Download WinSCP Installation package from this [Link](https://winscp.net/eng/download.php)
* Launch WinSCP.exe
* Enter the master node's public DNS under hostname. Click on **Advanced**.
* Under SSH, Click on **Authentication**. Upload the ppk key file and click on OK.
* Click on **Login** and then enter **hadoop** as the username.
* Drag and drop your python script onto the master node
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR16.PNG?raw=true)

## MAC/Linux users
* If you wish to transfer the movielens_ratings.py file, navigate to the directory where this script is present
* `scp -i kartik_emr.pem movielens_ratings.py hadoop@ec2-34-230-60-218.compute-1.amazonaws.com:/home/hadoop`

# Running the script 
* Go back to the ssh session(or start a new SSH session) and run the **ls** command to see your script
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR17.PNG?raw=true)

* Run your spark job using the following command:
`$ spark-submit --master local[*] movielens_ratings.py`

* The job will run for a few minutes and should produce some output. 

* Once you are done with your work, **terminate** your EMR cluster from the EMR console. If you forget to terminate it, you will get charged for the EMR resources even if they not in use. EMR is not covered by the free tier and a single node cluster costs $245 per month.  

* To terminate the cluster, select it from the EMR console and click on Terminate.
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR18.png?raw=true)
![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/EMR19.png?raw=true)
