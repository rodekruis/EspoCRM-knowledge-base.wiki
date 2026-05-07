You can find documentation and step-by-step guide on how to integrate EspoCRM with the following tools:

* [Kobo](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#integrate-espocrm-with-kobo)
* [Power Query (Excel & Power BI)](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#integrate-espocrm-with-powerbi-via-api)
* [121](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#121)
* RedRose
* [SendGrid](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#SendGrid) (emails)
* [Twilio Messaging](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#twilio-messaging-integration) (SMS, WhatsApp)
* [Twilio Flex (DEH)](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#twilio-flex-deh)
* [Africa's Talking](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#AfricasTalking) (SMS)
* [Azure AI Translator](https://learn.microsoft.com/en-us/azure/ai-services/translator/translator-overview)

# Integrate EspoCRM with KoBo
This article explains how to integrate espoCRM with kobotoolbox. In this example we are using the [IFRC server](https://kobonew.ifrc.org/). There are two options for doing this:
1. [Make a direct connection between KoBo and espoCRM through the REST functionality of KoBo](#option-1-direct-connection-through-kobo-rest-service)
2. [Use KoboConnect](#option-2-use-koboconnect)

For option 1 you don't need additional resources, but it has the following drawbacks:
- There is no support for images or other attachments
- It can take a lot of time to configure in the xlsform
- Debugging can be difficult and time consuming

Option 2 only requires some extra configuration of the Kobo REST Service.

All options are explained below, but first universal preparation steps are listed:

## Preparation
- Create all the fields in EspoCRM that you will need
- Create the corresponding layout(s)
- Create an API user in EspoCRM with a corresponding role

## Option 1: Direct connection through KoBo REST service
Below is a very short list of steps, this will be improved in the future
- Create your form in your preferred way
- Download the xlsform
- Create hidden fields with the "name" corresponding to the fieldnames in espoCRM
- Use calculations to "map" the answers to the questions of the survey, for example:
- Upload the updated xlsForm in KoBo
- Go to your form, click on settings and then REST Services
- Fill in the following things
    - endpoint: this is the API endpoint for the entity that you want to make a record for
    - Select fields subset: type all the fields you want to push to espoCRM (tip: you can paste a comma separated list)
    - Custom HTTP Headers: X-Api-Key - copy & paste the api key from the api user in EspoCRM
- Test and [debug](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#access-logs-via-ssh-putty)

## Option 2: use KoboConnect
See [KoboConnect docs](https://github.com/rodekruis/kobo-connect#espocrm).
Note: if debugging is needed, this can be done by [checking the logs of EspoCRM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#access-logs-via-ssh-putty)
> [!WARNING]  
> Be aware that boolean values are not send over the REST service by Kobo 
> Also, fields in EspoCRM cannot be Read-only, because it doesnot allow the REST service to enter information

# Integrate EspoCRM with PowerBI via API

This article explains how to integrate Espo CRM with Power BI. The steps are the same to integrate Espo with Excel (through Power Query)

Preparations in Espo:
1. Create an API user and role

Preparations in PowerBI:
1. Select get data, and then select web. Select Advanced.
2. Enter in the URL section: name of the Espo instance/api/v1/name of the entity 
3. In the HTTP request header, add “X-API-Key” and add your api key
4. Make sure to select connecting Anonymous in the "Access Web content" pop-up
5. Repeat that for all entities that you would like to add to PBI 

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/e4d2abe2-f416-422d-8789-bf662313ca27)


Tips

1. If you want to only export specific fields, add “?select=[field1,field2] after entity (f.e. name of the Espo instance/api/v1/name of the entity?select=[field1,field2])
2. Providing an API key makes PBI store it and it’s visible in an advanced editor, which can cause security risks. An option is to store the key in a text file on SharePoint in a password-protected folder. This is how it can look like from the Advanced Editor
   ```
   Source = Json.Document(Web.Contents(URL, [Headers=[#"Content-Type" = "application/json",
        #"X-Api-Key" = List.First(Table.ToList(Table.FromColumns({Lines.FromBinary(Web.Contents(
            "https://rodekruis.sharepoint.com/sites/team-XXXX/key.txt"),
            null, null, 1252)})))], RelativePath=path])),
   ```
3. Espo API has a limit of 200 results. The document has to change it is [here](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#setting-the-get-api-limit)
4. Instead of changing the limit, you can also apply pagination within PowerBI to make sure all records in Espo are loaded into the dashboard. To do so, you will need two Powerbi queries for each entity that you want to load.
  - The first query defines a function that will be used to load 1000 records from the entity in Espo:
    ```
      (offset) =>
      let
          URL = "<base_url>",
          path = "api/v1/<entity>?maxSize=1000&offset=" & Number.ToText(offset),
          Source = Json.Document(Web.Contents(URL, [Headers=[#"Content-Type" = "application/json", #"X-Api-Key" = <api_key>], RelativePath=path])),
          #"Converted to table" = Table.FromRecords({Source})
      in
          #"Converted to table"
    ```
   
  - The second query will keep on calling this function until all records of the entity in Espo have been loaded. To be able to call upon above function, we should name the query. Assuming we call the first query getRecords, the second query would look like:
    ```
      let          
          Source = List.Generate( 
                      ()  =>  [ offset = 1000, records = getRecords( 0 ) ], 
                      each not ( Table.RowCount([records]) = 1 ),
                      each [offset = [offset] + 1000 , records = getRecords( [offset] ) ],
                      each [records]
          ),
          #"Converted to Table" = Table.FromList(Source, Splitter.SplitByNothing(), null, null, ExtraValues.Error)
      in
          #"Converted to Table"
    ```

# 121

This article explains how to integrate espoCRM with 121. In this example we are using the APIs of the [121 staging server](https://staging.121.global/). For espoCRM we will use placeholder url `https://yourespourl.org`, so make sure to replace this when copying urls

## Preparation

- There is an espoCRM entity (for this manual we assume the Contact entity to be used) that is used for registrations, with following fields:
  - enum `status121`, with options: `notimported` and `imported`, default should be set to`notimported`
  - datetime `importdatetime121`
- There is an espoCRM entity called `transfers`, linked many-to-one to the registrations entity with following fields:
  - date `dateOfIssue`
  - integer `paymentNumber` (this should be auto-incremented per registration for each consecutive payment)
  - enum `status`, with options: `ordered`, `approved`, `pending`, `success`, `failed`, `retry`
  - integer `transferAmount`
  - datetime `transfer121`

## Steps

1. [Create a 121 User with permissions to create registrations and execute payments](#create-a-121-user-with-permissions-to-create-registrations-and-execute-payments)
2. [Create a global variables entity in EspoCRM](#create-a-global-variables-entity-in-espocrm)
3. [Create a flowchart for obtaining the auth Cookie](#create-a-flowchart-for-obtaining-the-auth-cookie)
4. [Create a flowchart for creating the registration in 121](#create-a-flowchart-for-creating-the-registration-in-121)
5. [Create a flowchart for doing payments in 121](#create-a-flowchart-for-doing-payments-in-121)
6. [Create a flowchart for showing 121 transfer status in espocrm](#create-a-flowchart-for-showing-121-transfer-status-in-espocrm)
7. [Create a flowchart for retrying failed transfers in 121](#create-a-flowchart-for-retrying-failed-transfers-in-121)

## Create a 121 User with permissions to create registrations and execute payments

- Go to the [121 swagger UI](https://staging.121.global/docs/#/)
- Make sure you are logged in with an admin account, if not use the [login](https://staging.121.global/docs/#/user/UserController_login) endpoint
- Create a new user via the [aidworker](https://staging.121.global/docs/#/user/UserController_createAw) endpoint, with following body (make sure to replace the password with a complex, generated password):

```json
{
  "email": "espo@system.org",
  "password": "password"
}
```

- Write down the `user.id` of the API response
- Create a new user-role via the [roles](https://staging.121.global/docs/#/user/UserController_addUserRole) endpoint, with the following body:

```json
{
  "role": "espo",
  "label": "Create user accounts and execute payments",
  "permissions": [
    "payment.create",
    "payment.read",
    "payment:transaction.read",
    "registration.create",
    "registration:attribute.update",
    "registration:fsp.update"
  ]
}
```

- Assign the espo-user to the espo role for the program in 121 you will use, via the [assign Aidworker](https://staging.121.global/docs/#/user/UserController_assignFieldValidationAidworkerToProgram) endpoint, with `userID` as written down and `programId` of the corresponding 121 program (can be found in the url if you login to the portal) the following body:

```json
{
  "roles": ["espo"]
}
```

## Create a global variables entity in EspoCRM

- Create a new entity called `GlobalVariable` in the [entity manager](https://yourespourl.org/#Admin/entityManager/create&)
- In this newly created entity create 2 `varchar` fields, with following names:
  - `key`
  - `value`
- Make sure key and value are the only fields of the [detail layout](https://yourespourl.org/#Admin/layouts/scope=GlobalVariable&type=detail&em=true)
- Go to [formula](https://yourespourl.org/#Admin/entityManager/formula&scope=GlobalVariable) and set the name equal to the key: `name = key;`
- Add a [new Global Variable record](https://yourespourl.org/#GlobalVariable/create), with following attributes
  - `key`: `espo@system.org`
  - `value`: set this to the password you had generated for the 121 user
- Add another [Global Variable record](https://yourespourl.org/#GlobalVariable/create), with following attributes
  - `key`: `121Cookie`
  - `value`: leave this empty

## Create a flowchart for obtaining the auth Cookie

- As preparation we need to create a [report](https://yourespourl.org/#Report), with the `121Cookie` on the report
  - create [new report](https://yourespourl.org/#Report/create/entityType=GlobalVariable&type=List) for the Entity GlobalVariable
  - set name to `121 - Get auth cookie`
  - with 2 Filters:
    - `Value`: `Is Empty` OR `Value`: `Modified at`: `Older than X days`: `10`
    - `Name`: `Equals`: `121Cookie`
- In espoCRM, go to Admin -> [Flowcharts](https://yourespourl.org/#BpmnFlowchart)
- Create a [new flowchart](https://yourespourl.org/#BpmnFlowchart/create), with following attributes
  - name: 121 - get auth Cookie
  - Target Entity Type: Global Variable
  - Then for the flowchart itself:
    - Create a `Timer Start Event`, for which you select the report created earlier as the `Target Report` and the set the scheduling on `30 1 * * *`
    - Create an action with name `Get token and save`, and following actions:
      - Execute Formula Script: `$key = record\attribute("GlobalVariable", "EspoidOfespo@system.orgRecord", "value");` (this retrieves the password for the espo@system.org account)
      - Send HTTP Request
        - `Request Type`: POST
        - `URL`: https://staging.121.global/api/user/login
        - `Headers`: leave empty
        - `Content Type`: application/json
        - `Payload`:
        ```json
        {
          "username": "espo@system.org",
          "password": "{$$key}"
        }
        ```
      - Execute Formula Script, to save the response body to the `121Cookie` record:
      ```
      $response = $_lastHttpResponseBody;
      $token = json\retrieve($response, 'access_token_general');
      value = $token
      ```
    - Create an end event and draw arrows

## Create a flowchart for creating the registration in 121

- First create a [report](https://yourespourl.org/#Report), with all registrations that are not yet in 121.
- Create a [new flowchart](https://yourespourl.org/#BpmnFlowchart/create), with following attributes

  - name: 121 - create registration in 121
  - Target Entity Type: Contact (or the entity you are using for registrations)
  - Then for the flowchart itself:

    - Create a `Timer Start Event`, for which you select the report created earlier as the `Target Report` and the set the scheduling on `*/5 * * * *` (every 5 mins)
    - Create an action with name `Create registration in 121`, and following actions:

      - Execute Formula Script: `$token = record\attribute("GlobalVariable", "IdOf121CookieRecord", "value")` (this retrieves the token to authenticate the espo@system.org account)
      - Send HTTP Request

        - `Request Type`: POST
        - `URL`: https://staging.121.global/api/programs/3/registrations/import (change the 3 for the correct program of 121)
        - `Headers`: Cookie:access_token_general={$$token}
        - `Content Type`: application/json
        - `Payload` (this depends on the 121 program configuration):

        ```json
        [
            {
                "preferredLanguage": "{$preferredLanguage}",
                "paymentAmountMultiplier": {$paymentAmountMultiplier},
                "firstName": "{$firstName}",
                "lastName": "{$lastName}",
                "phoneNumber": "{$phoneNumber}",
                "fspName": "{$fspName}",
                "whatsappPhoneNumber": "{$whatsappPhoneNumber}",
                "addressStreet": "{$addressStreet}",
                "addressHouseNumber": {$addressHouseNumber},
                "addressHouseNumberAddition": "{$addressHouseNumberAddition}",
                "addressPostalCode": "{$addressPostalCode}",
                "addressCity": "{$addressCity}",
                "referenceId": "{$referenceId}"
            }
        ]

        ```

      - Execute Formula Script, to save the response body to the `Contact` record:

      ```
      $response = $_lastHttpResponseBody;
      $countimported = json\retrieve($response, 'aggregateImportResult.countImported');
      ifThen($countimported == 1, importdatetime121=datetime\now());
      ifThen($countimported == 1, status121='imported');
      ```

      Please note that `importdatetime121` and `status121` should be fields in Contact (or the entity you are using for registrations)

    - Create an end event and draw arrows

## Create a flowchart for doing payments in 121

- Create a [report](https://yourespourl.org/#Report), with all transfers that due `today` or `in the past` and have status `approved`
- Create a [new flowchart](https://yourespourl.org/#BpmnFlowchart/create), with following attributes
  - name: 121 - do payment
  - Target Entity Type: Transfer
  - Then for the flowchart itself:
    - Create a `Timer Start Event`, for which you select the report created earlier as the `Target Report` and the set the scheduling on `0 9 * * *` (09:00 every morning)
    - Create an action with name `Transfer money in 121`, and following actions:
      - Execute Formula Script: `$token = record\attribute("GlobalVariable", "IdOf121CookieRecord", "value")` (this retrieves the token to authenticate the espo@system.org account)
      - Send HTTP Request
        - `Request Type`: POST
        - `URL`: https://staging.121.global/api/programs/3/payments (change the 3 for the correct program of 121)
        - `Headers`: Cookie:access_token_general={$$token}
        - `Content Type`: application/json
        - `Payload` (this depends on the 121 program configuration):
        ```json
        {
        "payment": {$paymentNumber},
        "amount": {$transferAmount},
        "referenceIds": {
            "referenceIds": [
            "{$contactId}"
            ]
        }
        ```
        If your using a different entity for registration data, make sure to replace `contactId`
      - Execute Formula Script, to save the response body to the `Transfer` record:
      ```
      $response = $_lastHttpResponseBody;
      $countimported = $response
      ifThen($countimported == 1, transfer121=datetime\now());
      ifThenElse($countimported == 1, status121='pending', status121='failed');
      ```
    - Create an end event and draw arrows

## Create a flowchart for showing 121 transfer status in espocrm

- Create a [report](https://yourespourl.org/#Report), with all transfers that have `pending` status
- Create a [new flowchart](https://yourespourl.org/#BpmnFlowchart/create), with following attributes
  - name: 121 - Get transfer status
  - Target Entity Type: Transfer
  - Then for the flowchart itself:
    - Create a `Timer Start Event`, for which you select the report created earlier as the `Target Report` and the set the scheduling on `*\30 * * * *` (every 30 minutes)
    - Create an action with name `Update transfer status`, and following actions:
      - Execute Formula Script: `$token = record\attribute("GlobalVariable", "IdOf121CookieRecord", "value")` (this retrieves the token to authenticate the espo@system.org account)
      - Send HTTP Request
        - `Request Type`: GET
        - `URL`: https://staging.121.global/api/programs/3/payments/transactions?minPayment={$paymentNumber}&referenceId={$contactId} (change the 3 for the correct program of 121)
        - `Headers`: Cookie:access_token_general={$$token}
        - `Content Type`: application/json
        - `Payload`: can be empty
      - Execute Formula Script, to save the response body to the `Transfer` record:
      ```
      $response = $_lastHttpResponseBody;
      $status = json\retrieve($response, '0.status');
      ifThenElse($status == 'success', status='success', status121='failed');
      ```
    - Create an end event and draw arrows

## Create a flowchart for retrying failed transfers in 121

- Manually set failed transfers to status: `retry`
- Create a [report](https://yourespourl.org/#Report), with all transfers that with status `retry`
- Create a [new flowchart](https://yourespourl.org/#BpmnFlowchart/create), with following attributes
  - name: 121 - retry payments
  - Target Entity Type: Transfer
  - Then for the flowchart itself:
    - Create a `Timer Start Event`, for which you select the report created earlier as the `Target Report` and the set the scheduling on `*\5 * * * *` (09:00 every morning)
    - Create an action with name `Retry transfer in 121`, and following actions:
      - Execute Formula Script: `$token = record\attribute("GlobalVariable", "IdOf121CookieRecord", "value")` (this retrieves the token to authenticate the espo@system.org account)
      - Send HTTP Request
        - `Request Type`: PATCH
        - `URL`: https://staging.121.global/api/programs/3/payments (change the 3 for the correct program of 121)
        - `Headers`: Cookie:access_token_general={$$token}
        - `Content Type`: application/json
        - `Payload` (this depends on the 121 program configuration):
        ```json
        {
        "payment": {$paymentNumber},
        "referenceIds": {
            "referenceIds": [
            "{$contactId}"
            ]
        }
        ```
        If your using a different entity for registration data, make sure to replace `contactId`
      - Execute Formula Script, to save the response body to the `Transfer` record:
      ```
      $response = $_lastHttpResponseBody;
      $countimported = $response
      ifThen($countimported == 1, transfer121=datetime\now());
      ifThenElse($countimported == 1, status121='pending', status121='failed');
      ```
    - Create an end event and draw arrows

# SendGrid

[SendGrid](https://sendgrid.com/en-us) is a cloud-based mass email service owned by Twilio. It offers a free plan with 100 emails/day; 510 has a paid account, contact Maarten to get access.

Set up on SendGrid:
1. Sign up and check the [Setup Guide](https://app.sendgrid.com/guide?integrate=true)
2. Create a [**sender identity**](https://app.sendgrid.com/settings/sender_auth), i.e. the “from” email address your recipients see in their inbox
3. Select [**SMTP relay**](https://app.sendgrid.com/guide/integrate/langs/smtp) and create an API key

### via SMTP
2. in EspoCRM, go to Administration -> Outbound Emails, and configure as shown on [SendGrid -> SMTP Relay](https://app.sendgrid.com/guide/integrate/langs/smtp)
3. select `Send Test Email` and verify that it works

### via API
If SMTP is disabled on the server that hosts EspoCRM, e.g., [A2 Hosting](https://kb.hosting.com/docs/using-external-smtp-servers-to-send-e-mail), you can still send emails via the SendGrid API, called via flowchart, using a task with action `Send HTTP Request`.

```
Request Type
POST
URL
https://api.sendgrid.com/v3/mail/send
Headers
Authorization: Bearer <my-API-key>
Content Type
application/json
Payload
{
  "personalizations": [
    {
      "to": [
        {
          "email": "{$to}"
        }
      ]
    }
  ],
  "from": {
    "email": "<system-email>",
    "name": "<system-name>"
  },
  "subject": "{$subject}",
  "content": [
    { "type": "text/html", "value": "{$body}" }
  ]
}
```

#### Instructions to unblock the automatic email notifications send by DEH (using Twilio SendGrid). 
These instructions apply to each Admin Center individually. If configured for the NS, it will enable email reception for NS email addresses.

1. Go to: Admin Center Microsoft
2. Navigate to Security
3. Select Email Collaboration
4. Go to Policy and Rules
5. Check Reply-All Storm detection settings

On top of that: 
1. Go to: Microsoft exchange Admin Center
2. Choose "Mail flow"
3. Go to: "Rules"
4. + Add a rule
5. Choose: Domain "sendgrid.net" (or other domain, like turbosmtp)
6. Set: the spam confidence level (SCL) to '-1' (not spam)

# WhatsApp integration for notifications
Enabling **one-way** WhatsApp notifications in EspoCRM. 

### Prerequisites: 
1. Active Twilio Account (ask CEA Data Specialist). 
2. EspoCRM Advanced Pack installed. 

### Steps: 

<details>
<summary>1. Create logger in 'Notification Overview' Entity. </summary>
<br>

**Steps**

1. Create new entity and add fields: 

* ID (optionally, automatically generated)
* status (enum, 'sent' & 'scheduled') 
* scheduledFor (date) - default today()
* whatsAppReceiver (phone number OR linked Entity) 
* twilioSid (text) 
* deliveryStatus (text) 

If multiple template notifications: 

* type (enum) - add dropdowns that represent the various message templates
* variable1 (text, appear if type includes variables) - or more in case of multiple variables

2. Create a flowchart that generates a new record in "Notification Overview" based upon your trigger. 

* status = 'scheduled'
* scheduledFor = ideal date to send out the message
* whatsAppReceiver = phone number or relatedEntity.phoneNumber (include country code in format: +316XXXXXXXX) 

![image](https://github.com/user-attachments/assets/da5528a3-52b9-4e16-bbc5-9d17598c0d86)
![image](https://github.com/user-attachments/assets/a012e31d-7781-47bb-af7b-f4899d039bfc)
</details> 

<details>
<summary>2. Prepare template messages. </summary>
<br>

**Steps**

1. In the Twilio Console go to the [template builder](https://console.twilio.com/us1/develop/sms/content-template-builder). 
2. Press "Create new" & create a message. For inspiration check the below examples. 
3. Press "Save and submit for approval". 
It should take just a minute to get your message approved. If not, please check what is wrong.
4. The details of the message should look like below. You will need the Content Template SID at a later stage. 

![image](https://github.com/user-attachments/assets/8904db38-fb92-4415-85c6-18e96d39608e)

<details>
<summary>Example template messages </summary>
<br>


A. Template message **"Text"** basic. 

> This is a test message for WhatsApp notification in EspoCRM Cameroon.

![image](https://github.com/user-attachments/assets/275c6b0f-f70e-466b-bcd1-042221559ec1)

B. Template message **"Call to action"**. 

> Dear, 
> This notification is an example for a call to action. Please notify your team member in one of the following ways. 
> Best, The Red Cross 510
> [Button: Call with Emie]
> [Button: access 510 website]

![image](https://github.com/user-attachments/assets/c0a65b7d-1f36-4c05-a462-6bd48ef03dde)

C. Template message **"Text" including variables.** 

> Dear {{name}},
> This is a test notification that includes number {{1}} and {{2}}. Also, it returns your phone number {{phonenumber}}.
> Thank you,
> Best, The Red Cross 510

![image](https://github.com/user-attachments/assets/dcc838e0-c13b-49cb-bfdb-db0985184bf7)
</details> 

</details> 

<details>
<summary>3. Create a report with records on "Notification Overview"</summary>
<br>

**Easy method**

1. Import [this report](https://github.com/user-attachments/files/17707287/Export_Report.csv) and adjust the Entity & filters according to your setup.

**Or manual method**

1. Create a new report type "List" on "Notification Overview"
2. Add columns

![image](https://github.com/user-attachments/assets/ef76e8d5-f4c6-413d-9975-492a8d0110e5)

3. Add filters  

* that find records with status = scheduled
* that find records scheduled for today or past

![image](https://github.com/user-attachments/assets/a4ce12a4-520b-4b44-b304-bc47b087e2d8)

4. Save & check it includes the correct records.
</details> 

<details>
<summary>4. Create flowchart to trigger WhatsApp notifications</summary>
<br>

**Easy method**

1. Import [this flowchart](https://github.com/user-attachments/files/17707264/Export_BpmnFlowchart.4.xlsx) and adjust formula script according to your setup.

**Or manual method**

1. Create flowchart for "Notification Overview" Entity
2. Add Timer Start Event for 9am daily (`00 9 * * *`) + `apply timezone = true`.
3. Add Task with Formula script to count the number of messages that were already send out today. 

```
$notificationIds = record\findMany('CSendMessages', 1000, 'createdAt', 'desc', 'date=', datetime\today(), 'status=', 'sent');
$notificationCount = array\length($notificationIds);
```

![image](https://github.com/user-attachments/assets/930f2aaf-56d1-442d-a1bf-cc57286b6749)

4. Add exclusive gateway (no action yet, proceed for now)
5. Add Task with: 
* Add: Execute Formula script 
* Adjust `To` into the phone number of your WhatsApp Receiver stored in "Notification Overview" (include country code, format: +316XXXXXXXX)
* Adjust `From` into your [WhatsApp sender in Twilio](https://console.twilio.com/us1/develop/sms/senders/whatsapp-senders)
* Adjust your [MessagingServiceSid](https://console.twilio.com/us1/develop/sms/services)
* Adjust your [ContentSid](https://console.twilio.com/us1/develop/sms/content-template-builder)
* Or add more ContentSid's in you have multiple templates you like to use.
* If you need variables, add them.
```
$twilioPayload = object\create();
object\set($twilioPayload, "To", string\concatenate("whatsapp:", assignedUser.phoneNumber) );
object\set($twilioPayload, "From", "whatsapp:+3197010255102");

object\set($twilioPayload, "MessagingServiceSid", "MG5a04705b4e02b9838fc0ca67985df14f");

// Set only one notification
// object\set($twilioPayload, "ContentSid", "HXfa95c750dbb4653e47bcb1fbc6feda96");

// Set multiple notifications
// Option 1: just text (basic)
ifThen(type=='type1', 
    object\set($twilioPayload, "ContentSid", "HX39e730b56bf19d7a4a0cd1817d449bbb"));
    
// Option 2: include variables
ifThen(type=='type2', object\set($twilioPayload, "ContentSid", "HX331041a50856bf733ec12cc407bfd8bc"));

ifThen(type=="type2", object\set($twilioPayload, "ContentVariables", string\concatenate("{\"name\": \"" , assignedUser.name               , "\",
                         \"1\": \"" ,    variable1                       , "\", 
                         \"2\": \"" ,    variable2                       , "\",
                         \"phonenumber\": \"" , assignedUser.phoneNumber , "\"
                        }")));

// Option 3: include pre-programmed call to action
ifThen(type=='type3', 
    object\set($twilioPayload, "ContentSid", "HXfa95c750dbb4653e47bcb1fbc6feda96"));

// If Sending SMS or freetext
// object\set($twilioPayload, "Body", body);
// object\set($twilioPayload, "To", assignedUser.phoneNumber );
// object\set($twilioPayload, "From", "+3197010255102");

// object\set($twilioPayload, "ContentVariables", json\encode(2, "TEST3455"));
```

![image](https://github.com/user-attachments/assets/328018f2-129c-4913-b95d-f98a36b1cda7)

* Add: Send HTTP Request
  * RequestType: `POST`
  * URL with [Twilio Account SID](https://www.twilio.com/console/projects/summary?_gl=1*1xftg69*_gcl_aw*R0NMLjE3MzAxMTczNTYuQ2owS0NRanc3UHk0QmhDYkFSSXNBTU14LV9LWjlMWFNXeVp1UXVfc1FDbEwzT2NQSnplQmt6TGxDV3d6YmJQWnFRVGNCU0lYaTJkanZ3Z2FBbzhXRUFMd193Y0I.*_gcl_au*MTQyNjM0MTA2MS4xNzI4NTQzOTkz*_ga*MjY2ODkzMzcyLjE3Mjg0NjA0MDQ.*_ga_RRP8K4M4F3*MTczMTM0ODMxNy44OS4xLjE3MzEzNTA3NjMuMC4wLjA.): 
`https://api.twilio.com/2010-04-01/Accounts/[twilio account SID]/Messages.json`
  * Headers: 
    * Generate encoded authentication header with [this website](https://www.blitter.se/utils/basic-authentication-header-generator/) and your [Twilio Account SID & Secret ](https://console.twilio.com/?frameUrl=%2Fconsole%3Fx-target-region%3Dus1)
  * Content Type: `application/x-www-form-urlencoded`
  * Payload from variable: `twilioPayload`

![image](https://github.com/user-attachments/assets/11decc63-5b35-4931-948b-ccac96966132)

* Add: Execute Formula Script: 
`$sid = json\retrieve($_lastHttpResponseBody, 'sid');`
`twiliosid = $sid;`

`$status = json\retrieve($_lastHttpResponseBody, 'status');`
`statustext = $status;`

![image](https://github.com/user-attachments/assets/e8648101-25a4-472f-933e-ed5769d62455)

6. Add Task to update status of Target Record to 'send'
![image](https://github.com/user-attachments/assets/34e78a05-4389-4a43-85ef-ada585dda93d)

7. Add 'End task'
8. Connect the GateWay to 'End event' **AND** 'Send Twilio Messages'
9. Configure Gateway: 
* Set Default event to "End event"
* Add formula to go to 'Send Twilio Messages' to cap the nr. of messages that can be send out per day. The messages will be queued in the report. 
`$notificationCount < 300`

![image](https://github.com/user-attachments/assets/cfdda0c9-ee68-48b6-ba47-8332b5017c25)

10. Save Flowchart. It should look like: 

![image](https://github.com/user-attachments/assets/b4377d12-ef9f-4379-9a7a-31d0dce184db)


</details> 

# Twilio Messaging integration SMS

To setup SMS messages in EspoCRM you need: 
1. An active Twilio Account (that has a Messaging Service).
2. The [EspoCRM Advanced Pack](https://www.espocrm.com/extensions/advanced-pack) (to use reports & flowcharts).
3. A dedicated entity in EspoCRM, e.g. `Message` or 'Notification Overview'. Read below more details. 
4. [OPTIONAL] A dedicated webhook for status callbacks, e.g. an Azure Function.

## Simple setup (without status callbacks)

The EspoCRM entity minimally needs the following fields:
* `text` (`text`)
* `to` (`varchar`)
* `twiliosid` (`varchar`)
* `deliveryStatus` (`enum`), with values e.g. `sent`, `delivered`, `failed`

First recover your Twilio Auth Token and Twilio Account SID (find it in Twilio > Account > API keys & tokens) and use them to generate an encoded authentication header, for example using [this website](https://www.blitter.se/utils/basic-authentication-header-generator/)
```
username: Twilio Account SID
password: Twilio Auth Token
```
the header should look like
```
Authorization: Basic <encoded key>
```

The messages can then be sent via a dedicated Flowchart, which needs to contain at least:
1. One `script task` that sets the variables `$auth`, containing the encoded authentication credentials, and the `$messagingservicesid`
```
$auth = 'Basic <encoded key>';
$messagingservicesid = '<my twilio messaging sid>';
```
You can find `<my twilio messaging sid>` in Twilio > Messaging > Services.

2. One `task` that first `Send HTTP Request` to the Twilio Messaging API then `Execute Formula Script` to save the twilio SID and update the delivery status
```
Request Type
POST
URL
https://api.twilio.com/2010-04-01/Accounts/<my twilio account sid>/Messages.json
Headers
Authorization: {$$auth}
Content Type
application/x-www-form-urlencoded
Payload
{
    "To": "{$to}",
    "MessagingServiceSid": "{$$messagingservicesid}",
    "Body": "{$text}"
}
```
```
Execute Formula Script
$sid = json\retrieve($_lastHttpResponseBody, 'sid');
twiliosid = $sid;
deliveryStatus = 'sent';
```
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/ed3584dc-be20-4cca-bfa8-93e2fecd967d)


## Advanced setup (with status callbacks)
TBI

# Twilio Flex integration (DEH)

> [!IMPORTANT] 
> The Digital Engagement Hub is developing a product which is a standardised engagement platform for use across the Red Cross movement. This is not to be confused with Twilio Messaging which is another product of Twilio and can also be integrated with EspoCRM as explained in the previous section. Please refer to the [latest docs](https://github.com/rodekruis/RED-X-DEH)

An omni-channel contact center with CRM integration for use across all Red Cross National Societies. This is a product for deploying digital services worldwide and leverages Twilio's communication capabilities mainly via [Twilio Flex](https://www.twilio.com/docs/flex) with [EspoCRM](https://www.espocrm.com/) as an underlying data storage and agent interface. The backend of this product is partly made possible via shared resources in [Azure](https://azure.microsoft.com/en-gb/). 

The product comprises two main tangible components:

- A Twilio Flex instance providing agents with functionality for receiving calls, Facebook Messenger, and WhatsApp via their device. (channels dependent on availability in country)
- An EspoCRM instance (embedded into Flex) allowing agents to retrieve and store relevant information relating to a person affected (PA) such as personal details, case information, interactions, etc.

## Glossary

| Terminology          | Definition                                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------------- |
| EspoCRM              | An open source CRM solution                                                                             |
| Azure                | Microsoft's cloud computing platform serving as backend                                       |
| Twilio Flex          | Cloud-based contact center solution provided by Twilio                                                  |
| Twilio Console       | UI of Twilio to manage accounts, buy and configure Twilio products such as Flex                                        |
| Agent                | Role of a user in Twilio Flex who interacts with PAs                                                    |
| Supervisor           | Role in Twilio Flex who manages agents and can see internal dashboards                                              |
| Admin                | Role in Twilio Flex with privileged access. Admins can login via SSO and via the Console                 |
| Person Affected (PA) | Person in need of assistance from the Red Cross, or more broadly speaking, these are the persons who engage with the Red Cross   |
| Case                 | A request, pertaining to a PA, which relates to a particular service that the Red Cross can assist with |
| Interaction          | Details contact between a PA & a Red Cross agent. This may be a call, SMS, WhatsApp, etc.               |
| Contact              | The entity name for the a PA in EspoCRM               |

## Deployment

See the [Deployment](docs/deployment/README.md) documentation.

## User Manuals

Agent manuals can be found [here (in progress)](inprogress)

Supervisor and admin manuals can be found [here (in progress)](inprogress)


## Operation

See the [Architecture](docs/operation/architecture.md) documentation for an understanding of the product's components.

See the [Troubleshooting](docs/operation/troubleshooting.md) guide for known issues and common problems.

If you want to adjust the Worker Skills configuration please see this [guide](docs/operation/worker-skills-structure.md)

See [Life Cycle Diagrams](docs/operation/lifecycle.md) for informaiton about the life-cycles of conversations and calls.

If the Azure Resources Stack profiles need different settings, this can be done by [updating a scaling profile](docs/operation/stack-scaling.md). In a similar way, the Terraform (State) Files could be [adjusted here](terraform).

# AfricasTalking

It is possible to send SMS messages through [AfricasTalking](https://africastalking.com/) from EspoCRM. We need:
1. An active AfricasTalking Account, with an active App.
2. The [EspoCRM Advanced Pack](https://www.espocrm.com/extensions/advanced-pack), to use flowcharts.
3. A dedicated entity in EspoCRM, e.g. `Message`.
4. [OPTIONAL] A dedicated webhook for status callbacks, e.g. an Azure Function.

## Simple setup (without status callbacks)

The `Message` entity needs to contain the following fields:
* `text` (`text`)
* `to` (`varchar`)
* `sentAt` (`datetime`)
* `messageId` (`varchar`)
* `cost` (`varchar`)
* `status` (`varchar`)
* `statusCode` (`enum`), with values 100, 101, 102, 401, etc. see complete list in the [AfricasTalking API docs](https://developers.africastalking.com/docs/sms/sending/bulk)

Recover your AfricasTalking username and API key (find it in AfricasTalking > Home > Apps).

The messages can then be sent via a dedicated Flowchart, which needs to contain at least:

1. One `task` that first `Send HTTP Request` to the AfricasTalking API then `Execute Formula Script` to save the AfricasTalking  message ID
```
Request Type
POST
URL
https://api.africastalking.com/version1/messaging
Headers
Accept: application/json
apiKey: <your API key>
Content Type
application/x-www-form-urlencoded
Payload
{
    "username": "<your username>",
    "to": "{$to}",
    "message": "{$text}"
}
```
```
Execute Formula Script
status = json\retrieve($_lastHttpResponseBody, 'SMSMessageData.Recipients.0.status');
statusCode = json\retrieve($_lastHttpResponseBody, 'SMSMessageData.Recipients.0.statusCode');
cost = json\retrieve($_lastHttpResponseBody, 'SMSMessageData.Recipients.0.cost');
messageId = json\retrieve($_lastHttpResponseBody, 'SMSMessageData.Recipients.0.messageId');
if (status == "Success") {
    sentAt = datetime\now();
}
```
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/26323051/92e80767-a4ab-4676-a45a-0fb1d610f769)


## Advanced setup (with status callbacks)
TBI

# Azure AI Translator

Translations happen via Flowchart Task which consists of three actions:

1. `Execute Formula Script` to prepare the HTTP Request payload.
```
$body = string\concatenate('{ "Text": "', myField, '"}');
$translatorPayload = string\concatenate('[', $body, ']');
```
2. `Send HTTP Request` to the Azure AI Translator API. In the URL, replace `targetLanguage` with [a valid ISO 639-1 Language Code](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes) (e.g. 'ar').
```
Request Type
POST
URL
https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&to=targetLanguage
Headers
Ocp-Apim-Subscription-Key: <your API key>
Ocp-Apim-Subscription-Region: westeurope
Content Type
application/json
Payload from variable
translatorPayload
```
2. `Execute Formula Script` to read the response and save it to a field.
```
myTranslatedField = json\retrieve($_lastHttpResponseBody, '0.translations.0.text');
```
