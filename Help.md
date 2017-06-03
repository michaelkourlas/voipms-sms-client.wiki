# Contents

* [Quick Start](#quickstart)
* [Settings](#settings)
  * [Account](#account)
  * [Notifications](#notifications)
  * [Synchronization](#synchronization)
  * [Network](#network)
  * [Database](#database)
* [Donations](#donations)
* [Contacting the Developer](#contacting_the_developer)
* [Reporting Bugs](#reporting_bugs)

# Quick Start

1. Go to the VoIP.ms [Manage DID menu](https://voip.ms/m/managedid.php) and open the configuration options for the DIDs you wish to use with the app. Ensure that the *Enable SMS* option is enabled.

2. Go to the VoIP.ms [API Configuration menu](https://www.voip.ms/m/api.php) and:
   * enable API access for your VoIP.ms account;
   * set an API password (which is **distinct** from your account password); and
   * set the list of approved IP addresses to "0.0.0.0".

3. Go the *Settings* page in the app and set:
   * the *Email address* field to the email you use to sign into the VoIP.ms portal (**not** your SIP username); and
   * the *Password* field to the API password which you set above.

4. Go the *Settings* page in the app and select the *DIDs (phone numbers)* option. Select the DIDs you wish to use with the app.

# Settings

## Account

### Enabling SMS on you DIDs

The DIDs you wish to use with the app must have the SMS function enabled. Go to the VoIP.ms [Manage DID menu](https://voip.ms/m/managedid.php) and open the configuration options for the DIDs you wish to use with the app. Ensure that the *Enable SMS* option is enabled.

### Email address and API password

This app requires access to the VoIP.ms API in order to retrieve SMS messages from your VoIP.ms account. Go to the VoIP.ms [API Configuration menu](https://www.voip.ms/m/api.php) and:
* enable API access for your VoIP.ms account;
* set an API password (which is **distinct** from your account password); and
* set a list of approved IP addresses (or "0.0.0.0" to allow access from any IP address).

When signing into this app using the *Settings* page in the app, set:
* the *Email address* field to the email you use to sign into the VoIP.ms portal (**not** your SIP username); and
* the *Password* field to the API password which you set above.

### DIDs (phone numbers)

This app can send and receive messages from multiple DIDs (phone numbers) in your account at a time. Go the *Settings* page in the app and select the *DIDs (phone numbers)* option. Select the DIDs you wish to use with the app.

## Synchronization

You can initiate a synchronization with the VoIP.ms servers by swiping down on the conversations list.

Synchronization tends to use up a lot of data if you don't have the "Retrieve only recent messages" option enabled, so you should minimize how often you do it. In general, it is only necessary to synchronize:

*   when you first install the application, in order to download all messages from VoIP.ms, and
*   when you want to keep the local copy of SMS messages and the server copy in sync.

In general, it is not necessary to perform a synchronization to retrieve new messages; all new messages are downloaded automatically when the main conversations screen is loaded and when a push notification is received.

This limited update only looks at messages dated after the most recent message stored locally (similar to the "Retrieve only recent messages" option), so it uses less data.

### Synchronization interval

You can configure the application to perform synchronizations automatically. Smaller intervals consume more battery life.

Note that it is not necessary to schedule automatic synchronizations simply to retrieve new messages. All new messages are downloaded automatically when the main conversations screen is loaded and when a push notification is received.

### Message retrieval start date

When the application synchronizes with the VoIP.ms servers, it only retrieves messages on or after the message retrieval start date.

By default, this date is set to the date you installed the application. It is recommended that you set this to the date on which you created your VoIP.ms account, so that all of your SMS messages will be downloaded during synchronization.

### Retrieve only recent messages

Normally, synchronization retrieves all messages dated on or after the message retrieval start date. You can configure synchronization to retrieve only those messages from the VoIP.ms servers that are dated after the most recent message that is stored locally by enabling this option.

This option significantly reduces the amount of data that synchronization uses.

### Retrieve deleted messages

Normally, synchronization does not retrieve messages that have been deleted locally. You can choose to restore these messages during synchronization by enabling this option.

### Propagate local deletions

Normally, synchronization does not delete messages stored on the VoIP.ms servers that were deleted locally. You can choose to do this by enabling this option.

### Propagate remote deletions

Normally, synchronization does not delete messages stored locally if they have been deleted from the VoIP.ms servers. You can choose to do this by enabling this option.

**Note**: Once you delete a message from the VoIP.ms servers, you can't put it back! This is true even if the message is stored locally. The VoIP.ms SMS API does not allow you to upload messages to the VoIP.ms servers.

## Notifications

### Push notifications

This application supports push notifications using Firebase Cloud Messaging. Push notifications are automatically setup when selecting DIDs if notifications are enabled.

However, if setup fails for whatever reason, you can configure them manually by:
* accessing the settings for your DIDs on the VoIP.ms [Manage DID menu](https://voip.ms/m/managedid.php);
* enabling the *SMS URL Callback* feature; and
* entering the following URL into the neighbouring field: [https://us-central1-voip-ms-sms-9ee2b.cloudfunctions.net/notify?did={TO}](https://us-central1-voip-ms-sms-9ee2b.cloudfunctions.net/notify?did={TO})

If push notifications are configured correctly, VoIP.ms will send a callback to Google when your DID receives a text message. Google will then forward the callback to your device using Firebase Cloud Messaging.

To protect your privacy, the callback is configured to **only** include your DID. It does not include the text of individual messages.

### Regular notifications

If push notifications could not be enabled or if you are using the F-Droid version of the app, you will still receive notifications whenever a new message is received during synchronization with the VoIP.ms servers if notifications are enabled. 

This can be a reasonable substitute for push notifications if automatic synchronization is enabled, though obviously this solution consumes more battery life.

## Database

### Import database

This option imports the database from a specified file. The database must be in the standard SQLite binary database format and must have the database name and tables required by the app.

### Export database

This option exports the database to a specified file. This allows you to make backups of the database in case you delete messages from the VoIP.ms servers or simply want to avoid re-downloading them all from the servers after resetting your phone.

### Clean up database

This option allows you to remove certain data from the database that might be considered outdated or no longer useful, such as:
* metadata associated with deleted messages, which is stored in case you want to delete these messages from VoIP.ms; and 
* messages and metadata associated with a DID you no longer use, which is stored in case you start using this DID again.

### Delete database

This option deletes the entire database.

# Donations

If you'd like, you can make a donation to the developer using [PayPal](https://paypal.me/kourlas). Note that making a donation does not unlock any additional features.

# Reporting Bugs

If you believe you've found a bug, feel free to file a report at the project's GitHub repository [here](https://github.com/michaelkourlas/voipms-sms-client/issues).

# Contacting the Developer

If you have any further questions, feel free to contact the developer at [michael@kourlas.com](mailto:michael@kourlas.com).