Once you have installed the ThreatMapper Management Console, you need to register an admin user and obtain the API key needed by the ThreatMapper sensors.

## Initial Configuration

1. Open the Console in a browser (https://x.x.x.x):
    
    ![Initial Login](https://github.com/deepfence/ThreatMapper/blob/master/images/df-reg-1.png)

2. Create a new account. Once one user has been registered, additional users are added by invitation from an admin user:

    ![Account Registration](https://github.com/deepfence/ThreatMapper/blob/master/images/df-reg-2.png)
    
    Account Registration details are private to your Management Console, and are not shared with Deepfence or other third parties.

3. Obtain the Deepfence API key from the console. Go to `Settings` -> `User Management` and make note of the API key; you will need it when deploying the Deepfence sensors. 

Once the Console has started, it will begin to acquire the Threat Intel feed data; this can take several minutes, or up to an hour.  You can check the status on the Console, at `Settings` -> `Diagnosis`; look for the **System Status** report.
