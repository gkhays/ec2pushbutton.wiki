### Add AWS IAM User

In order to use the `ec2pushbutton` utility, you must have a valid user. It is best to not use the root user. Follow the steps below to create a suitable account. Navigate to the AWS IAM service and select users.

![Users](images/iam-users.png)

From there, click on the add user button.

![Add User](images/add-user.png)

Enter a user name. For our purposes, a non-console user is sufficient so choose the programmatic access type. Click on `Next: Permissions`.

![User Details](images/user-details.png)

We may use an existing group, so I chose the built-in `PowerUsers` one. We can actually restrict access further but we can revisit it at a later time.

![User Permissions](images/user-permissions.png)

![Review User](images/review-user.png)

![Success](images/user-success.png)

Show the secret as we will need both the key and secret to enter into the login credentials screen of the `ec2pushbutton` app.
![Secret](images/secret.png)
