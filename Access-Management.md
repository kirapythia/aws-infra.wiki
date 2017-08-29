# Access Management

## Enforcing Multi-Factor Authentication

The environment is setup to require the use of an MFA device for all IAM users. This requirement is applied to promote security as reliable user access is critical to the environment's maintainability.

The enforcing policy in use is the one taken directly from the official 
[AWS User Guide: Enable Your Users to Configure Their Own Credentials and MFA Settings](http://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_users-self-manage-mfa-and-creds.html). The only difference is that the group's name is `Admins_Force_MFA` and allows access to more than just EC2.

To read more about Multi-factor authentication as concept, please refer to [Wikipedia article](https://en.wikipedia.org/wiki/Multi-factor_authentication).

## Adding new users

There are two distinct phases in enabling new users to access the environment as described below.

### 1. Creating the IAM user

These steps are to be done by an existing administrator user who wants to create the new user account.

 1. User with administrator access logs in to AWS Console
 1. Navigate to `IAM > Users` and click the `Add user` button
 1. Set user details
    - User name **should** be user's email address - this is not required but helps maintainability a lot when the direct contact email is also the user name
    - Check _"AWS Management Console access"_, leave _"Programmatic access"_ unchecked
    - Check "Require password reset" if not already checked
 1. Click `Next: Permissions` button at the bottom right of the screen
 1. Add user to group `Admins_Force_MFA`
 1. Click `Next: Review`
 1. If everything looks to be in order, click `Create user`
 1. Send login credentials to user by email
    1. At the rightmost side of the list view click `Send email`. This produces a readily formatted email containing login link and user account name. Send this email to the user.
    1. If not prompted, send another email to the user with the password.
       - **Do not** put user name and password into same email
       - **Do** remember to send the password as well

### 2. First login and setting up MFA device

This section has been written from the perspective of the new user who has received the aforementioned emails.

As prerequisite, install TOTP compatible authenticator application to your mobile phone, such as Google Authenticator.

> Google Authenticator is available for wide range of mobile phones and devices. If you can't find _"Google Authenticator"_ from your mobile device's app store, you can find the full list of supported platforms from [Wikipedia: Google Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator)

 1. Navigate to the link given in the invite email.
 1. Login using provided username and password.
 1. Navigate to `IAM > Users >` and click your account's name - not the checkbox! This is your email address assuming the account was created using recommendations from previous section.
 1. Navigate to `Security credentials` and click the pen icon next to label _Assigned MFA Device_. As its type, choose _Virtual_.
 1. Setup the MFA device application by following the instructions on the screen.
 1. Logout and login. The login should now ask your MFA token and after successful login you should have access to all resources within the AWS account.