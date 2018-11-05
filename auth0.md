Auth0 is a service that takes are of user authentication and client/api authentication across 
all the Resound apps.

## Setup

1. Create an [Auth0](https://auth0.com/) account if you don't have one already
1. Log into your Auth0 dashboard and click on **APIs**
1. Click on the **+ CREATE API** button
![](https://raw.githubusercontent.com/wiki/ProjectResound/planning/images/auth0_create_api.png)
1. Fill out the fields:
    * **Name** can be anything you choose.
    * **Identifier** should be the URL of the Resound API endpoint. This will be the`AUTH0_AUDIENCE` value.
    * **Signing Algorithm** must be RS256
[[/images/auth0_create_api_fields.png]]
1. Click **CREATE** to finalize the Auth0 api. This will also create an Auth0 Client.
1. Click on **Clients** and you'll notice a new client with (test) appended to its name. Click on that.
In the screenshot, this is *Resound API*
[[/images/auth0_clients.png]]
1. Click on 'Settings' in the Clients page and keep note of the Client ID. This will be the `AUTH0_CLIENT_ID` value.
[[/images/auth0_clients_settings.png]]
1. There is also a **Domain** field. This is the value that will be used in `AUTH0_DOMAIN` 
1. Scroll down in the 'Settings' page to **Allowed Callback URLs** and put in the URL of where
the Resound Store + Manage client will be. Make sure this is exact, matching https or http, with, or without a slash. This
will be the value used in `AUTH0_CALLBACK_URL`
1. Click on **Advanced Settings** on the bottom, and click **OAuth**.
[[/images/auth0_client_advanced_oauth.png]]
1. Select **RS256** in the JsonWebToken Signature Algorithm dropdown.
1. Click on **SAVE CHANGES**

## Custom Login Page
If you want a login screen other than the default Auth0 one, or want to run in a multi-tenant way, you can set it up one of two ways:

### easy setup ###
Use the [auth0-scripts repo](https://github.com/ProjectResound/auth0-scripts) to set the github webhook to automatically get relevant changes to Auth0 rules or login pages.

### manual setup ###
1. Copy the code in `custom_login.html`
1. Log onto auth0's management page and go to https://manage.auth0.com/#/login_page
[[/images/auth0_custom_login_settings.png]]
1. Toggle 'Customize Login Page' to ON
1. Pull down `DEFAULT TEMPLATES` and select `Lock`
1. Paste what you copied from `custom_login.html` into the code editor
1. Scroll down and hit `SAVE`

The values noted above will be the values you use in your environment variables for Resound API and the client apps.

## Email Setup

You'll want your Resound app to send emails for account verification and password resets. You'll need to set
up [email handling](https://auth0.com/docs/email) in Auth0.