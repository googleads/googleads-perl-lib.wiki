# Using OAuth 2.0

##Introduction

An authorization method is a schema the client application uses to gain access to account information. AdWords supports several authorization methods including ClientLogin and OAuth2.0. If you are still using an email address and a password to access the API, you are using the ClientLogin method which is now [deprecated and is scheduled for sunset](https://developers.google.com/accounts/docs/AuthForInstalledApps).

Previously, in a [blog post](http://googleadsdeveloper.blogspot.com/2012/08/oauth-in-ads-apis.html) we've covered general aspects of OAuth2.0 authorization and its benefits. This article will focus on using these methods within the [official Perl client library](http://code.google.com/p/google-api-adwords-perl/).

##Creating an application identifier

In order to use the OAuth2.0 authorization with Google services, you need to create an application identifier and secret (also known as client ID and client secret).

Visit [Google Cloud Console](https://cloud.google.com/console) and:

1. Create a new project (or use an existing project)
1. Click the project to open
1. On the left panel, click on **APIs & auth** to expand the menu, and then click on **Registered apps**
1. Click on **Register App**
1. Choose either **Native Application** or **Web Application** depending on the style of your application
    * If you wish to use our sample code [generate\_offline\_credentials.pl](https://github.com/googleads/googleads-perl-lib/blob/master/examples/oauth/generate_offline_credentials.pl) to generate a refresh token, then you have to choose **Native Application**.
    * If you choose **Web Application**, you will also need to write your own web application that can complete the OAuth 2.0 flow.
1. Click **Register** to complete the steps.  Client ID and client secret will be available underneath the **OAuth 2.0 Client ID** section (click to expand it if it’s not already expanded).

<img src="https://lh5.googleusercontent.com/-pIBySF-6Zkw/Up4dEDu3b5I/AAAAAAAAAfk/n1ydyPtn4lc/w870-h478-no/screen-for-wiki.png" />

The Client ID and secret values are the parameters you will need in the next step.

##Setting up the client library

All required settings can be configured via the relevant API configuration file [adwords.properties](https://github.com/googleads/googleads-perl-lib/blob/master/adwords.properties). You can also set them on the OAuth2 Handler, as is demonstrated in the [generate\_offline\_credentials.pl example](https://github.com/googleads/googleads-perl-lib/blob/master/examples/oauth/generate_offline_credentials.pl) .

For the different flows of using OAuth2 there are 2 main ways to configure the library. The primary way of configuring your application to use OAuth2 is the [Web/Installed Applications](#WebInstalledApplications). Otherwise there is the [Service Accounts](#ServiceAccounts) flow of configuring your application.

###<a name="WebInstalledApplications"></a>Web/Installed Applications

For general information on the [web application flow](https://developers.google.com/accounts/docs/OAuth2WebServer) or the  installed application flow, please see the [OAuth2 Documentation](https://developers.google.com/accounts/docs/OAuth2InstalledApp).

The required parameters are:
```perl
### OAuth2 ###
    
# All these values are found in the Google API Console.
oAuth2ClientId=INSERT_OAUTH_CLIENT_ID_HERE
oAuth2ClientSecret=INSERT_OAUTH_CLIENT_SECRET_HERE
...

```

There is a recommended parameter, the `oAuth2RefreshToken`, but we recommend running the [generate\_offline\_credentials.pl example](https://github.com/googleads/googleads-perl-lib/blob/master/examples/oauth/generate_offline_credentials.pl) to get the correct value. See the [OAuth2.0](https://developers.google.com/accounts/docs/OAuth2InstalledApp) documentation for more details.


###Running the generate_offline_credentials.pl example

Each of our [client libraries](https://developers.google.com/adwords/api/docs/clientlibraries) provides a simple example of how to execute a request with OAuth2.0 authentication. For Perl see the [generate\_offline\_credentials.pl example](https://github.com/googleads/googleads-perl-lib/blob/master/examples/oauth/generate_offline_credentials.pl). The example requires **Installed App** application type client identification.

Provided the configuration file was set up correctly, you will get an authentication URL and a  prompt for the verification string when running this example from the command line. Copy and paste the auth URL into a browser to obtain the verification string. You will need to log in with your AdWords account credentials.

<img src="https://lh3.googleusercontent.com/-JT98Oob54ro/UGBKTDeCjkI/AAAAAAAAAHM/oU7D0D1nJc0/s716/blog1.png" />

Once you type (or copy) the verification string back to the example, you should see the query result. With this result, you should be able to update your [adwords.properties](https://github.com/googleads/googleads-perl-lib/blob/master/adwords.properties#L64) with the correct `oAuth2RefreshToken`.

###<a name="ServiceAccounts"></a>Service Accounts

For general information on the service accounts flow, please see the [OAuth2 Documentation](https://developers.google.com/accounts/docs/OAuth2ServiceAccount).

The required parameters are:
```perl
### OAuth2 ###

# All these values are found in the Google API Console.
oAuth2ClientId=INSERT_OAUTH_CLIENT_ID_HERE
oAuth2ClientSecret=INSERT_OAUTH_CLIENT_SECRET_HERE

# In order to user the library for service accounts you need to transform your
# p12 certificate as generated by the Google API Console to PEM format. And make
# sure no password is set.
# In Linux/Unix systems with openssl installed you can execute.
# > openssl pkcs12 -in {private-key}.p12 -out {private-key}.pem -nodes
#
oAuth2ServiceAccountEmailAddress=INSERT_OAUTH_CLIENT_EMAIL_HERE
oAuth2ServiceAccountDelegateEmail=INSERT_EMAIL_OF_ACCOUNT_TO_IMPERSONATE_HERE
oAuth2ServiceAccountPEMFile=INSERT_PATH_TO_YOUR_CERTIFICATE_FILE_HERE
...
```
Another requirement is an unsigned PEM file. This is generated from the p12 (PKCS12) file supplied by the apis console. For more information on this, see the [README](https://github.com/googleads/googleads-perl-lib/blob/master/README#L169).

Keep in mind that the use of service accounts for accessing AdWords API requires user impersonation because a service account itself can't have direct access to an AdWords Account, that is why the delegated email address is a required parameter. Setting up impersonation requires setup a Google Apps Domain for business. Refer to [this Help Center article](http://support.google.com/a/bin/answer.py?hl=en&answer=162106&topic=2759255&ctx=topic the support article) for more information on this matter.