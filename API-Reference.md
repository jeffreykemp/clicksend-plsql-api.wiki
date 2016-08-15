## PROCEDURE send_sms ##

Send a message by SMS.

* **p_mobile** - recipient's mobile phone number - preferably international no. starting with +
* **p_message** - message text, max 960 characters
* **p_sender** - sender name or phone number
* **p_schedule_dt** - (optional) date/time to schedule (default is immediate)
* **p_country** - (optional) country of recipient number
* **p_reply_email** - (optional) email to send any replies to
* **p_custom_string** - (optional) any tracking data for the message
* **p_priority** - priority for the queue; lower numbers are pulled from the queue first. Default is 3.

## PROCEDURE init ##

Configure the Clicksend API for your environment. Any parameter may be changed as required; parameters not explicitly set will be left unchanged.

* **p_clicksend_username** - your Clicksend username
* **p_clicksend_secret_key** - your Clicksend API Key
* **p_api_url** - if not set, the default https Clicksend endpoint will be used - change this if you are using Method 2 (Reverse Proxy)
* **p_wallet_path** - your Oracle wallet path (Method 1)
* **p_wallet_password** - your Oracle wallet password (Method 1)
* **p_default_sender** - default sender (mobile number or 11-char name) to use if not explicitly specified
* **p_default_country** - default country for recipients (default is Australia)
* **p_default_voice_lang** - default voice language for text-to-speech
* **p_default_voice_gender** - default voice gender (`'male'` or `'female'`) for text-to-speech (default is female)
* **p_voice_preamble** - text to prefix all voice calls (default is `'.....'` which puts a pause at the start)
* **p_log_retention_days** - number of days to retain email logs (used by purge_logs)
* **p_queue_expiration** - failed emails wait in the queue for this many seconds (default is 24 hours)
