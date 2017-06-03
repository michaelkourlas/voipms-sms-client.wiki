# Contents

*   [Quick Start](#quickstart)
*   [Settings](#settings)
    *   [Account](#account)
    *   [Synchronization](#synchronization)
    *   [Notifications](#notifications)
    *   [Database](#database)
*   [Donations](#donations)
*   [Contacting the Developer](#contacting_the_developer)
*   [Reporting Bugs](#reporting_bugs)

# Quick Start

1. Go to the VoIP.ms [Manage DID menu](https://voip.ms/m/managedid.php) and open the configuration options for the DIDs you wish to use with the app. Ensure that the "Enable SMS" box is checked at the bottom of the page.
2. Go to the VoIP.ms [API Configuration menu](https://www.voip.ms/m/api.php) and:
   * enable API access for your VoIP.ms account;
   * set an API password (which is **distinct** from your account password); and
   * set the list of approved IP addresses to "0.0.0.0".
3. Go the *Settings* page in the app and set:
   * the *Email address* field to the email you use to sign into the VoIP.ms portal (**not** your SIP username); and
   * the *Password* field to the API password which you set above.
4. Click the *DIDs (phone numbers)* option in *Settings* and select the DIDs you wish to use with the app.

# Settings

## Account

### Enabling SMS on the DID

For this app to work, the DIDs you wish to use with the app must have the SMS function enabled. This can be done by editing your DID from the [Manage DID menu](https://voip.ms/m/managedid.php). On your DID page, make sure the "Enable SMS" box is checked at the bottom of the page.

### Email address and API password

This app requires access to the VoIP.ms API in order to retrieve SMS messages from your VoIP.ms account.

As such, before using this app, please ensure that you have used the VoIP.ms [API Configuration menu](https://www.voip.ms/m/api.php) to:

*   enable API access for your VoIP.ms account;
*   set an API password (which is **distinct** from your account password); and
*   set a list of approved IP addresses (or "0.0.0.0" to allow access from any IP address).

When signing into this app in Settings, please use:

*   the email address you use to sign into the VoIP.ms portal (**not** your SIP username); and
*   the API password which you set above.

### DIDs (phone numbers)

This application send and receive messages from multiple DID (phone number) in your account at a time.

As such, before using this application, you must select a DID from a list of SMS-enabled DIDs in your VoIP.ms account in Settings.

## Synchronization

You can initiate a synchronization with the VoIP.ms servers by swiping down on the conversations list.

Synchronization tends to use up a lot of data if you don't have the "Retrieve only recent messages" option enabled, so you should minimize how often you do it. In general, it is only necessary to synchronize:

*   when you first install the application, in order to download all messages from VoIP.ms, and
*   when you want to keep the local copy of SMS messages and the server copy in sync.

In general, it is not necessary to perform a synchronization to retrieve new messages; all new messages are downloaded automatically when the main conversations screen is loaded and when a push notification is received.

This limited update only looks at messages dated after the most recent message stored locally (similar to the "Retrieve only recent messages" option), so it uses up a lot less data.

### Synchronization interval

You can configure the application to perform synchronizations automatically. Smaller intervals consume more battery life.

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

This application also supports push notifications using Google Cloud Messaging. To enable push notifications:

*   make sure your device is connected to the Internet, then enable notifications in Settings; and
*   access the SMS settings for your DID on the VoIP.ms portal and enable the 'SMS URL Callback' feature, entering the following URL into the neighbouring field: [http://voipmssms-kourlas.rhcloud.com/sms_callback?did={TO}](http://voipmssms-kourlas.rhcloud.com/sms_callback?did={TO})

You can make changes to VoIP.ms DID settings [here](https://voip.ms/m/managedid.php).

The application will attempt to configure the URL callback feature for you automatically when you enable notifications; this second step is only necessary if the automatic configuration fails.

When push notifications are enabled, the application stores your DID and GCM registration ID on a server run by the developer. When your DID receives a text message, VoIP.ms will send a callback to the server. The server will then forward the callback to your device using Google Cloud Messaging.

To protect your privacy, the server **only** links DIDs with GCM registration IDs and tells your device when to sync with the VoIP.ms servers. It does not process or store the text of individual SMSes.

### Regular notifications

If you'd rather not enable push notifications for whatever reason, the application can also simply display notifications whenever a new message is received during synchronization with the VoIP.ms servers. This can be a reasonable substitute for push notifications if automatic synchronization is enabled, though obviously this solution consumes more battery life.

## Database

### Edit message database

This option exports the message database in JSON format and allows you to make changes to it using a text editor.

This allows you to make backups of the database in case you delete messages from the VoIP.ms servers or simply want to avoid re-downloading them all from the servers after resetting your phone.

### Delete message database

This option deletes the entire SMS message database. This option is useful if you want to clean out old messages associated with a DID you no longer use.

# Donations

If you'd like, you can make a donation to the developer using Google's in-app purchase feature in $0.99 CAD increments (or the equivalent in your local currency) using the Donate option in the application's main menu.

The in-app purchase is consumed immediately after you make the donation, so you can donate as many times as you'd like! :)

If you'd rather donate via PayPal, please click [here](https://paypal.me/kourlas).

**Note**: Making a donation does not unlock any additional features.

# Reporting Bugs

If you believe you've found a bug, feel free to file a report at the project's GitHub repository [here](https://github.com/michaelkourlas/voipms-sms-client/issues).

# Contacting the Developer

If you have any further questions, feel free to contact the developer at [michael@kourlas.net](mailto:michael@kourlas.net).