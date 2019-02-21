API: Webhooks\
Difficulty: ⚫⚪⚪⚪\
Requirements: [IFTTT Account (Free)](https://ifttt.com), [Postman](https://www.getpostman.com/), Mobile phone

This mini project will show you how to set up a webhook that triggers when an extract refresh succeeds and sends you a text. Webhooks are a way for services to be notified of events that happen in Tableau Server/Online. This example will show you the basics of getting a simple integration set up.

### Set up the receiving service
1. If you do not already have an IFTTT account you can sign up for one [here](https://ifttt.com).
2. Once logged in, go to **My Applets** and create a new applet.
3. Select **this**, then search for "webhooks" and select it.
4. Choose the trigger of **Receive a web request**.
5. Give your event a name (remember this for later) and click **Create trigger**.
6. Select **that**, then click on **SMS**. If this is your first time using the SMS service you will need to connect it by adding and verifying your phone number.
7. Choose the action of **Send me an SMS**. 
8. Edit the message that is being sent and click **Create action**.
9. Click Finish.

### Test the IFTTT setup
1. Go to your **MY Applets** page and click on the **Services** tab
2. Click on **Webhooks**.
3. Click on **Settings**.
4. Find the URL on the page and go there. It should look something like `https://maker.ifttt.com/use/<key>`.
5. Under "Make a POST or GET web request to:" edit the {event} to what you named your event above.
6. Click **Test It** and you should get a text!
7. Copy down the full URL you see under "Make a POST or GET web request to:" as we will need this to set up our webhook. It should look something like this: `https://maker.ifttt.com/trigger/ExtractSendText/with/key/makF46ZIbtPbEv3CJTal_t`\
_Note: make sure the event name is in there, it may not copy directly._

### Set up the Postman collection
1. Download the [Postman collection for Webhooks](https://github.com/tableau/webhooks-docs/blob/master/Postman-Collection-Tableau-Webhooks.json).
2. Open [Postman](https://www.getpostman.com/)
3. Click **File** > **Import** and choose the Postman collection you downloaded. The collection appears on the left.
4. To configure the variables in the collection, click the ellipsis beside the collection name in the left sidebar.
5. Click **Edit**.
6. Click the Variables tab, change the Tableau_Server variable to the correct server. Click **Update**.

### Sign in to your server
1. Drill down on the collection (this tutorial will be using JSON) and click **Sign-in**, this will create a new tab for your request.
2. Click on **Body** and you should see the following:
```json
{
  "credentials": {
     "site": {
        "contentUrl": ""
     },
     "name": "<Replace_Me>",
     "password": "<Replace_Me>"
  }
}
```
3. Add your specific site, username and password to the body.\
_Note: the contentUrl is what you see in the address bar when you go to that site on Server/Online. For example: "My Awesome Site" might be "myawesomesite"._
```json
{
  "credentials": {
     "site": {
        "contentUrl": "myawesomesite"
     },
     "name": "janedoe",
     "password": "securepassword123"
  }
}
```
4. Click **Send**
5. If everything was successful, below the body you should see a response similar to this:
```json
{
    "credentials": {
        "site": {
            "id": "7ah7244b-g106-4f70-b5cb-960053c9982qu",
            "contentUrl": "myawesomesite"
        },
        "user": {
            "id": "db9lo9b2-1hg3-46h4-824f-6a09abid109cx"
        },
        "token": "QHUpb3fsRH6AQuQhfharpRQ|UZgGfdcaAOokMtFaNOfHKd7CcbB0My8QWLf"
    }
}
```
6. Go back to where you set the server variable and set the Site_ID and Tableau_Auth_Token variables with information in the response.

### Create the webhook
1. Next, in the side panel click on **Create a webhook** then click on **Body** and you should see the following:
```json
{
   "webhook": {
      "webhook-source": {
         "webhook-source-event-workbook-created": {}
      },
      "webhook-destination": {
         "webhook-destination-http": {
            "method": "POST",
            "url": "https://<REPLACE_ME>"
         }
      },
      "name": "MY_WEBHOOK"
   }
}
```
2. First change "webhook-source-event-workbook-created" to be "webhook-source-event-datasource-refresh-succeeded".
3. Then paste in the url from IFTTT.  Finally, give your webhook a name. Your body should look something like this:
```json
{
   "webhook": {
      "webhook-source": {
         "webhook-source-event-datasource-refresh-succeeded": {}
      },
      "webhook-destination": {
         "webhook-destination-http": {
            "method": "POST",
            "url": "https://maker.ifttt.com/trigger/ExtractSendText/with/key/makF46ZIbtPbEv3CJTal_t"
         }
      },
      "name": "ExtractSendText"
   }
}
```
4. Click **Send**. If it was successful you should receive a response like this:
```json
{
    "webhook": {
        "webhook-source": {
            "webhook-source-event-datasource-refresh-succeeded": {}
        },
        "webhook-destination": {
            "webhook-destination-http": {
                "method": "POST",
                "url": "https://maker.ifttt.com/trigger/ExtractSendText/with/key/dngF46ZImxFbEv3CJTzm_t"
            }
        },
        "id": "58a6c974-4f5c-42c0-b766-8c5d877a6d6f",
        "name": ""
    }
}
```
5. Again, update the variable list with the ID of your new webhook.

### Test your webhook
1. In the side panel click on **Test webhook** and click **Send**. You should receive a text!
2. To try it out for real, publish an extract to your server and run a refresh. If you did everything correctly you should receive a text!

### Challenge exercises
Now that you know the basics of webhooks, try implementing the following bonus challenges.
1. Change the output method.
2. Create a different webhook for workbooks being added.