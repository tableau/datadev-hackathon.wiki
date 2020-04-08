**API**: Webhooks \| REST API\
**Difficulty**: ⚫⚫⚪⚪\
**Requirements**: [Postman (Free)](https://www.getpostman.com/), [Free Developer Site](https://developer.tableau.com), [Glitch Account (free)](https://glitch.com/)

This mini-project will show you how to set up a webhook that sends a notification to your Slack whenever a workbook is updated. Webhooks let you build custom applications or workflows that react to events that happen in Tableau. They have a payload of information and are sent to a specific URL for a receiving web service.
For this tutorial, you are going to send to a Glitch application, and not to Slack directly. Tableau is sending a specific paylod when the event is fired, the payload varies based on the type of event, but it is fixed. But if you want to send a message using Incoming Webhooks in Slack, the HTTP POST request is different from the payload that Tableau is sending. You need a middlemen to translate the Tableau payload to the payload that Slack is expecting. This middlemen is going to be our Glitch application. 

### Set up Slack to send messages using Incoming Webhooks
All the instructions can be found on the [Slack website](https://api.slack.com/messaging/webhooks).

Once you have created a Slack app, copy and paste your webhook URL in a safe space. It should look like this: 
`https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`
You will need it later.

### Remix the Glitch project to create your own
1. **Remix** the Glitch project by clicking [here](https://glitch.com/~tableau-slack-webhooks)
2. _Optional_ - Sign in to Glitch to save your work for later
3. Modify the constant: SLACK_URL with your unique Slack webhook URL that you got in the previous step. The URL should look like: `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`
4. Copy and Paste the URL of your Glitch project in a safe place. You can find your Glitch project by clicking on the top left icon: "Show" > "In a New Window". Your Glitch's URL should look like: `https://[project-name].glitch.me/`

_Optional:
If you want to edit the message sent to Slack, you need to edit: slackBody.text field_


### Set up the Postman collection
You created a Glitch project that is going to receive a webhook from Tableau Server/Online, transform the webhook payload to fit Slack's requirements, and send the transformed payload to Slack. You now need to set up Tableau Online to send the webhook to the Glitch project. First, let's get the environment set up.
1. Download and open [Postman](https://www.getpostman.com/).
2. Download the [Postman collection for Webhooks](https://cdn.jsdelivr.net/gh/tableau/webhooks-docs@master/Postman-Collection-Tableau-Webhooks.json) (Right-click and **Save As**).
3. Click **File** > **Import** > **Choose Files** and choose the Postman collection you downloaded. The collection will then appear on the left.
4. To configure the variables in the collection, click the cog in the top right corner of the window. This will open the **Manage Environments** window.
5. Click **Add** at the bottom.
6. Give your environment a name based on the Tableau Online site you plan to use for this mini-project. If you do not have access to a server you can sign up for a free development sandbox site through our [Developer Program](http://tableau.com/developer/get-site)!
7. Next, add the following variables that are specific to your Tableau Server instance. If you are using a server versioned 2019.4 or higher you can use the more secure [Personal Access Token](https://help.tableau.com/current/server/en-us/security_personal_access_tokens.htm) (pat-name & pat-secret), otherwise, add username & password.

Variable | Current Value
--- | ---
server | `https://10ax.online.tableau.com/`
username | `jamiedata`
password | `SecureP@$$word`
pat-name | `demo`
pat-secret | `1qKESh1AtahNA1bn68+Gg==:fHmahHT2sK2j6eHE3CSHrFakemPpkey3ku`

_Note: To create a Personal Access Token go to your Tableau Server and click your profile icon in top right. Select **My Account Settings**, on that page find **Personal Access Tokens** and type in a name for your token and click **Create new token**. Copy and take note of the token somewhere as you will not be able to see the token again._

8. Click **Add**
9. Close the **Manage Environments** window.
10. Make sure that the dropdown box to the left of the cog you used to open the **Manage Environments** window is set to the environment you just created. This will populate the variables in the collection with your actual Server values.

### Sign in to your server
Authenticate into the Tableau Server.
1. Drill down on the webhooks collection on the left (this tutorial will be using JSON) and click on the **Sign-in** item (depending on what variables you set earlier choose the username & password option or the personal access token option), this will create a new tab for your request.
2. Click on **Body** and you should see the following (or similar with user/pass):
```json
{
  "credentials": {
     "site": {
        "contentUrl": ""
     },
     "personalAccessTokenName": "{{pat-name}}",
     "personalAccessTokenSecret": "{{pat-secret}}"
  }
}
```
3. Add your Tableau Server site content URL to the body.\
_Note: the contentUrl is what you see in the address bar when you go to that site on Server. For example: "My Awesome Site" might be "myawesomesite"._
```json
{
  "credentials": {
     "site": {
        "contentUrl": "myawesomesite"
     },
     "personalAccessTokenName": "{{pat-name}}",
     "personalAccessTokenSecret": "{{pat-secret}}"
  }
}
```
4. Click **Send**
5. If everything was successful, below the body you should see a response similar to this:
```json
{
    "credentials": {
        "site": {
            "id": "7ah7244b-g106-f4k3-b5cb-960053c9982qu",
            "contentUrl": "myawesomesite"
        },
        "user": {
            "id": "db9lo9b2-1hg3-46h4-824f-6a09abid109cx"
        },
        "token": "QHUpb3fsRH6AQuQhfharpRQ|UZgGf4k3aAOokMtFaNOfHKd7CcbB0My8QWLf"
    }
}
```
6. Take note of the response text somewhere as you will need it for subsequent requests. 
7. Open the **Manage Environments** window again and select your environment to update it. Add the following new variables based on the response text:

Variable | Current Value
--- | ---
site-id | `7ah7244b-g106-f4k3-b5cb-960053c9982qu`
tableau-auth-token | `QHUpb3fsRH6AQuQhfharpRQ\|UZgGf4k3aAOokMtFaNOfHKd7CcbB0My8QWLf`
8. Click **Update** and close the window.

### Create the webhook

1. Next, let's add variables to our environment for the webhook itself. Open the **Manage Environments** window again, click on your environment and add the following variables:

Variable | Current Value
--- | ---
webhook-source-api-event-name | `webhook-source-event-workbook-updated`
webhook-url | `https://[project-name].glitch.me/incoming`
webhook-name | `my_first_webhook`

_Note: you can see a list of the available webhook events in the [documentation](https://github.com/tableau/webhooks-docs#events). The URL is the one that you noted from IFTTT earlier and you can choose any name you like._

2. Click **Update** and close the window.

3. In the side panel click on the **Create a webhook** item then click on **Body** and you should see the following:
```json
{
   "webhook": {
      "webhook-source": {
         "{{webhook-source-api-event-name}}": {}
      },
      "webhook-destination": {
         "webhook-destination-http": {
            "method": "POST",
            "url": "{{webhook-url}}"
         }
      },
      "name": "{{webhook-name}}"
   }
}
```
4. The variables will be populated automatically from the variables you just set. You may also notice your tableau-auth-token is being used in the headers.
5. Click **Send**. If it was successful you should receive a response like this:
```json
{
    "webhook": {
        "webhook-source": {
            "webhook-source-event-workbook-updated": {}
        },
        "webhook-destination": {
            "webhook-destination-http": {
                "method": "POST",
                "url": "https://[project-name].glitch.me/incoming"
            }
        },
        "owner": {
            "id": "b9c3217d-t38t-4248-f4k3-97736a2ee9d8",
            "name": "jamiedata"
        },
        "id": "58a6c974-4f5c-f4k3-b766-8c5d877a6d6f",
        "name": "mini_project_1"
    }
}
```
5. You want to take note of the id of the webhook and add it to our environment variables. Again, open the **Manage Environments** window and add a variable called `webhook-id` with the id you see in the response (ie: `58a6c974-4f5c-f4k3-b766-8c5d877a6d6f`).
_Note: make sure you grab the webhook id and not the owner id!_

### Test your webhook
Let's make sure it works.
1. In the side panel, click on the **Test webhook** item and click **Send**. 
2. If it is successful you will receive the following response
```json
{
    "webhookTestResult": {
        "body": "{\"result\": \"success\"}",
        "id": "58a6c974-4f5c-f4k3-b766-8c5d877a6d6f",
        "status": 200
    }
}
```
Even if the test is successful, you will not receive a Slack message as the payload is empty.

### Try it out for real
Now let's see it from actual workbook update.
1. Using the Web Edit on Tableau Online, edit an existing work and save it.
_Note: No need to change anything on the workbook, save is going to trigger the Webhooks_
2. If you did everything correctly you should receive a Slack message! Congratulations! 


<img src="https://devplat-hit-counter.glitch.me/counter.png?fallback=slack_workbook_mini" alt="" style="display:none;visibility:hidden;" aria-hidden="true">