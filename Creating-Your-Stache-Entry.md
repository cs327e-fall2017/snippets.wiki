# IAM Login Information

First get your login information from AWS IAM. You'll need your console link and the username and password that you created while following the IAM creation guide.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/consolelink.png)

Find your console link by going to the IAM service in the AWS console. Your username and password should have been set earlier. You can change these things by going to the user section and clicking on the account.

# Stache Entry

Go to [stache.utexas.edu](http://stache.utexas.edu) and login with your UT credentials. Click new entry.

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/stacheside.png)

Then you need to paste in the JSON string within the secret box as per the assignment guide.

Your string should look something like this:
```
{
  "aws-username": "Admin",
  "aws-password": "433j0fjerffj",
  "aws-console-link": "https://420355820193.signin.aws.amazon.com/console"
}
```

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/stachesecret.png)

Then finally just share your entry with the Professor and the TAs. And then don't forget afterwards to check the read only box so that you generate your link and read key (those two will be placed in your submission file). 

![](https://github.com/cs327e-fall2017/snippets/blob/master/Images/stacheshare.png)

Lastly if you want to verify your Stache entry you can paste the contents of your secret into a JSON validator online and make sure that it is valid JSON. Then you can also test your AWS/IAM account by going to the console link in your browser and typing the username and password that you supplied and see if it logs in. If it is successful then you have verified that it works!