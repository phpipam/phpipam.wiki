This doc explains how we were able to configure SAML for phpipam using Google as the IdP

Google: Set up your own custom SAML application: https://support.google.com/a/answer/6087519?hl=en

### 1: SAML app config in Google Admin
- Go go your [Google Admin Dashboard](https://admin.google.com/Dashboard)
- Select Apps → SAML apps → Create a new SAML App
- Select the _“Setup my own custom App”_ option 
- Copy the SSO URL and the Entity ID from this page & download the certificate 

![Create a new SAML App](https://dl.dropboxusercontent.com/s/o08rc2wyeyzppqw/1.png?raw=1)

- On the next page provide a name and icon for phpipam. This is what will appear to user in the Google Apps grid. 

   _Note: It's currently a "feature" that you can't change the name or icon after saving the app so make sure this is what you want it to be._

![SAML App Name](https://dl.dropboxusercontent.com/s/yo3v8eor0y5omlv/2.png?raw=1)

- Enter a placeholder URL in the ACS and Entity fields. You’ll return and update these URLs after configuring IPAM. Leave Signed Response unchecked, and Name ID as email, format UNSPECIFIED. 

![Placeholder](https://dl.dropboxusercontent.com/s/iaugzourwrdj624/3.png?raw=1)

- There are no additional required Attribute Mappings. Click Finish to save the SAML application. 

- Turn on the SAML App per the instructions in this Google Support doc: https://support.google.com/a/answer/6087519?hl=en
    - Note: Depending on domain size this process could take 24 hours to propagate permissions to users. Even when a user can see the SAML app they may fail authentication during the first 24 hours after creating a new app. 

### 2: Calculate your IDP cert fingerprint
_There are many way to do this. This method is simple and reliable._

- Take the .pem cert you downloaded from Google Admin and open it with a text editor. 
- Take the contents of that cert and past it into the X.509 cert field at: https://www.samltool.com/fingerprint.php. 
- Change the Algorithm to sha256 and click Calculate Fingerprint. 
- Copy the FingerPrint to use in IPAM Admin

### 3: Configure IPAM Admin

- Log into IPAM and go to _Administration → Authentication Methods_

![Auth Methods](https://dl.dropboxusercontent.com/s/9mtzjql6erhinmy/4.png?raw=1)

- From the Create new menu select _Create New SAML2 Authentication_

- Enter the requested information and click Add to save the configuration 
    - Description: `Whatever works so you know which IdP was used to configure`
    - Use Advanced Settings: `false`
    - IDP Issuer: `Entity ID you gathered in the first step setting up the Google SAML Application`
    - IDP Login url: `ACS Url you gathered in the first step setting up the Google SAML Application` 
    - IDP logout url: `Whatever you’d like. I just use the IPAM login page`
    - IDP Cert fingerprint: `Gathered above from the .pem file`
    - IDP Cert algorithm: `sha256`

![SAML2 Connection Settings](https://dl.dropboxusercontent.com/s/d5dft7rrhwipt9v/5.png?raw=1)

- You should now see a SAML2 authentication method listed under _Administration → Authentication Methods_

### 4: Configure IPAM Users to use SAML

- Log into IPAM and go to _Administration → Users_

- Create a new user or update an existing. Note: if updating make sure their username in IPAM matches their GSuite email address. 

- Enter required info
  - Real Name = `Real Name`
  - Username = `email@company.com`
  - e-mail = `email@company.com`
  - User Role = select correct role for you deployment 
  - Authentication Method = Switch this to SAML2 (name of your auth method from above)
  - Set remaining values as needed and add user. 

![User Creation](https://dl.dropboxusercontent.com/s/75disu84jv0xmx4/6.png?raw=1)

- You should now see the user in the User management list with the correct Auth method.
- Repeat for other new users or update existing users. 
- Make sure you have at least one local admin account in case you’re unable to login via SAML.

### 5: Gather the IPAM ACS Url to be used in Google Apps
- Log out of IPAM
- On the login page you should see a new option. _“You can login with SAML2 here.”_
- Right click the _“here”_ link and copy the link address. It should be something like `https://custom_name_here/saml2/`


### 6: Complete Google Apps Configuration
- Navigate back to the SAML App you created in Google Apps in Step 1
- Edit the _“Service Provider Details”_ section. 
- Paste the `https://custom_name_here/saml2/` URL you gathered from the previous step into the ACS Url for your app. 
- Paste it again into the Entity ID field and remove the trailing `/saml2/` so the reads `https://custom_name_here`
- Start URL remains blank and other settings the same as configured from Step 1. 
- Save changes


### 7: Test SAML Authentication

There two methods to login via SAML. 

- Navigate to your default IPAM login page and click the link for You can login with SAML2 here
or
- From an app like Gmail open the Google Apps Grid and find the new IPAM SAML app you created. 

### Troubleshooting Login Issues

- Is the configuration in GApps is more than 24 old? Permissions can take up to 24 hrs to propagate to users.
- Confirm the user is in an GApps OU with access to the IPAM SAML app. 
- Verify the username in IPAM matches the complete primary email of the user in GApps.
- Verify the user in IPAM is configured to use SAML2 for Auth. 
- Do normal web troubleshooting steps (Incognito, etc).
- Use tools such as the Chrome Extension [here](https://chrome.google.com/webstore/detail/saml-message-decoder/mpabchoaimgbdbbjjieoaeiibojelbhm?hl=en) or the Firefox tool [here](https://addons.mozilla.org/en-US/firefox/addon/saml-tracer/) to verify the SAML messages are valid. (passing the correct name, urls are correct, etc.)