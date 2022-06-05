I just visit [app.quantibly.com](http://app.quantibly.com/)
I watched there is huge problem in registration. 
While I put email. Then otp goes to the email. But I keep this following otp in form then again and again showing fill the full box . But I keep those as website wants.

And so I can't verify my email and can't register in [app.quatibly.com](http://app.quatibly.com/)


Sign up page test cases :::

Step 1.
Enter the necessary fields: Organisation name and Email 
Validate the fields:

Verify the email ID: Send a verification to the entered Email ID after a successful validation

Email Validation

Test for some invalid emails with cases like: without @, without(.), without domain, without alphabets before @. In such cases the user should be prompted to enter a valid email address and the user shouldn’t be signed up.

Test for valid email addresses by entering valid email addresses and then click on signup. User should be registered successfully.

Password Validation

Check the password for less value than the minimum characters specified. Enter a password of less than 8 characters and then click on signup. The user should see a message to enter a value between 8 to 16 characters and shouldn’t be signed up.

Log in page test cases :::
#1) Verify if a user can log in with a valid username and password.

#2) Verify if a user cannot log in with an invalid username or password. Check permutation and combinations of this

Forget password test cases :::
Verify if the login is possible with a valid password.

Verify if the separate row for entering the password is visible.

Verify the limit of characters for password matches with the specified range.

Check if the password is masked or visible in the form of asterisks to ensure secured login.

Check if the backspace or delete keys help in removing entered information in case wrong credentials are entered.

Check if an error message appears for an invalid password.

Check if the login is possible with the new password after the password is reset.

Verify that login is not possible with the wrong credentials.

Verify that login is only possible within the specified time limit after the password is entered.

Verify if the font size, color, and style match the specified requirements.

Test plan :::
Test plan 



Writing test cases (which is an important task for a tester in application testing) requires experience and a keen eye for detail to build scenarios. This means that an application tester needs to focus on creating a set of variables or conditions which will help him to determine whether the software meets requirements and functions lawlessly. To reduce that hassle, we have compiled a list of use cases that you need to test a signup or login page. We hope they will help you to create more error-free Register/Login pages.

Before starting

You should gather all the customer requirements you can. The list of requirements which can be useful are:

FirstName

Confirm Password

LastName

Address

UserName

PhoneNumber

Email ID

Gender

Password

Required fields are:

Email ID

UserName

Password

Confirm Password

Validation for fields:

Email

Password: It should have alphanumeric, Length should be 8 to 32.

PhoneNumber: Phone Number should have only Numbers, Country code is required

After successful Verification email should send to the user On Required fields * should show. Now, let’s begin with our test cases. Although most testers use Bugzilla or other test management tools to maintain test cases, you can also use Excel or spreadsheets






