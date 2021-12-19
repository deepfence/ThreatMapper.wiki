The first Admin Console user is created through the [Initial Registration](Console-Initial-Configuration) process.  This is a one-time process; further users must be invited to the Console by an existing Admin user.

## Configure Email

You should configure an Email relay first, so that invitation emails can be sent.

1. Go to **Settings** > **Email Configuration**

2. Select the mailer type

### Configuring Google SMTP

For more information, see [Set up a device or app to send email through Google Workspace](https://support.google.com/a/answer/176600?hl=en#zippy=%2Cuse-the-gmail-smtp-server).

First, provide:

 * An appropriate Google Workspace email address (one for which you can generate an App Password)
 * The SMTP server and port, for example `smtp.google.com`, port `465`

You will need to generate an **App Password**:

 * Go to [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
 * Under **Select App**, chose **Others** and enter a name, for example, "ThreatMapper"
 * Click the **Generate** button.

If the 'App Password' facility is not available, please refer to your Google Workspace administrator.

Copy the password that has been generated, and enter it into **App Password** field.  Save settings.

### Configuring Amazon SES

For more information, see [Using Amazon Simple Email Service](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/send-email.html).

 * Provide an email address to identify the email sender
 * Specify an [Amazon SES Region](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/regions.html)
 * Provide the Access and Secret keys (see here: [Programmatic Access](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys))

Save the email configuration.

## Sending Invitations to New Users

Go to **Settings** > **User Management** and select **Send Invite**.  Provide:

 * The email address of the user to invite
 * The role the user should be given

This will send an invitation to the user with a registration link (URL).  The URL is valid for 24 hours only.


## Neither of these options work for me

You can manually generate invite URLs and send those though any suitable means (email, messaging, etc):

 * Create a placeholder Google SMTP mailer instance

When you use any mailer type, including your placeholder one, the Management Console will generate an invitation URL and display it in addition to attempting to send the email invitation:

```
Invite sent. Invite url: https://AA.BB.CC.DD/#/invite-accept/?invite_code=ac72380d0ace4e4a461b7261a4c2795. 
Invite will expire after 24 hours.
```
