# INDEX #

* [PROCEDURE send_sms](#procedure-send_sms)
* [PROCEDURE send_mms](#procedure-send_mms)
* [PROCEDURE send_voice](#procedure-send_voice)

**Account info**
* [FUNCTION get_account_details](#function-get_account_details)
* [FUNCTION get_credit_balance](#function-get_credit_balance)
* [FUNCTION get_sms_history](#function-get_sms_history)

**Message queue/job management**
* [PROCEDURE create_queue](#procedure-create_queue)
* [PROCEDURE drop_queue](#procedure-drop_queue)
* [PROCEDURE purge_queue](#procedure-purge_queue)
* [PROCEDURE push_queue](#procedure-push_queue)
* [PROCEDURE create_job](#procedure-create_job)
* [PROCEDURE drop_job](#procedure-drop_job)
* [PROCEDURE purge_logs](#procedure-purge_logs)
* [PROCEDURE create_purge_job](#procedure-create_purge_job)
* [PROCEDURE drop_purge_job](#procedure-drop_purge_job)

**Other**
* [PROCEDURE init](#procedure-init)

## PROCEDURE send_sms ##

Send a message by SMS.

* **p_mobile** - recipient's mobile phone number (preferably international no. starting with `+`)
* **p_message** - message text, max 960 characters
* **p_sender** - sender name or phone number
* **p_schedule_dt** - (optional) date/time to schedule (default is immediate)
* **p_country** - (optional) country of recipient number
* **p_reply_email** - (optional) email to send any replies to
* **p_custom_string** - (optional) any tracking data for the message
* **p_priority** - priority for the queue; lower numbers are pulled from the queue first. Default is 3.

Example (+61411111111 is a free test number, no msg will be sent or charged)
```
begin
  clicksend_pkg.send_sms
    (p_sender  => 'Mr Tester'
    ,p_mobile  => '+61411111111'
    ,p_message => 'Hi, message sent at '
               || to_char(systimestamp,'DD/MM/YYYY HH24:MI:SS.FF')
    );
  clicksend_pkg.push_queue;
  commit;
end;
```

## PROCEDURE send_mms ##

Send a multi-media message by MMS.

* **p_mobile** - recipient's mobile phone number (preferably international no. starting with `+`)
* **p_subject** - subject line, max 20 characters 
* **p_message** - message text, max 1500 characters
* **p_media_file_url** - link to a jpg or gif file, up to 250kB, anything else must be converted first; some devices only accept up to 30kB
* **p_sender** - sender name or phone number
* **p_schedule_dt** - (optional) date/time to schedule (default is immediate)
* **p_country** - (optional) country of recipient number
* **p_reply_email** - (optional) email to send any replies to
* **p_custom_string** - (optional) any tracking data for the message
* **p_priority** - priority for the queue; lower numbers are pulled from the queue first. Default is 3.

Example (+61411111111 is a free test number, no msg will be sent or charged)
```
begin
  clicksend_pkg.send_mms
    (p_sender         => 'Mr Tester'
    ,p_mobile         => '+61411111111' -- 
    ,p_subject        => 'testing mms'
    ,p_message        => 'testing '
                      || to_char(systimestamp,'DD/MM/YYYY HH24:MI:SS.FF')
    ,p_media_file_url => 'https://s3-ap-southeast-2.amazonaws.com/jk64/jk64logo.jpg'
    );
  clicksend_pkg.push_queue;
  commit;
end;
```

## PROCEDURE send_voice ##

Send a text-to-voice message to a phone number.

* **p_phone_no** - phone number to call (preferably international number starting with `+`)
* **p_message** - message (to be converted to speech) max 1200 characters
* **p_voice_lang** - [language code](http://docs.clicksend.apiary.io/#reference/voice/voice-languages/voice-languages)
* **p_voice_gender** - (optional) `'male'` or `'female'` - default to global setting
* **p_schedule_dt** - (optional) date/time to schedule (default is immediate)
* **p_country** - (optional) country of recipient number
* **p_custom_string** - (optional) any tracking data for the message
* **p_priority** - priority for the queue; lower numbers are pulled from the queue first. Default is 3.

Example (+61411111111 is a free test number, no msg will be sent or charged)
```
begin
  clicksend_pkg.send_voice
    (p_phone_no     => '+61411111111'
    ,p_message      => 'Hello. This message was sent on '
                    || to_char(systimestamp,'fmDay DD Month YYYY "at" HH:MI am, SS "seconds"')
                    || '. Have a nice day.'
    ,p_voice_lang   => 'en-gb' -- British English
    ,p_voice_gender => 'male'
    ,p_schedule_dt  => sysdate + interval '2' minute
    );
  clicksend_pkg.push_queue;
  commit;
end;
```

## FUNCTION get_account_details ##

Returns a JSON string with details of your account, including stats and account balance. Refer to the [Clicksend documentation](http://docs.clicksend.apiary.io/#reference/account/account-collection/get-account) for the format of the string.

```
begin
  dbms_output.put_line( clicksend_pkg.get_account_details );
end;
```

## FUNCTION get_credit_balance ##

Returns your account balance (numeric) in your account's currency.

```
select clicksend_pkg.get_credit_balance from dual;
```

## FUNCTION get_sms_history ##

Returns a log of messages sent from your clicksend account (regardless of whether via this API or otherwise).

```
select * from table(clicksend_pkg.get_sms_history(sysdate-100,sysdate));
```

## PROCEDURE create_queue ##

Create the queue and related queue table for asynchronous messages. The queue is a required component for the API. The procedure has the following optional parameters:

* **p_max_retries** - (default is 10) allow this many failures before giving up on a message
* **p_retry_delay** - (default is 60) wait this many seconds before trying a failed message again

```
exec clicksend_pkg.create_queue;
```

## PROCEDURE drop_queue ##

Drop the queue and related queue table.

```
exec clicksend_pkg.drop_queue;
```

## PROCEDURE purge_queue ##

Purge any expired (failed) messages stuck in the queue. It takes the following optional parameter:

* **p_msg_state** (default is EXPIRED) - msg_state to purge; NULL means ALL messages in the queue get dropped

```
exec clicksend_pkg.purge_queue;
```

## PROCEDURE push_queue ##

Send all messages in the queue. This can be done synchronously or asynchronously. This pulls any messages from the queue in order of priority, enqueue time, and calls the Clicksend API for each.

If the call to Clicksend fails on any particular message, it will stop further processing (messages sent up to that point will be successful). The failed message will be delayed in the queue for at least 10 seconds, and retried a maximum of 60 times before being dumped in the exception queue.

* **p_asynchronous** (default is TRUE)

If `p_asynchronous = FALSE` (i.e. synchronous), the session will be COMMITted first and the queue processed in the calling session. The calling process will wait until the queue has been processed. This is the recommended setting for calling [`push_queue`](#procedure-push_queue) from a job set up for this purpose.

```
exec clicksend_pkg.push_queue(p_asynchronous => false);
```

If `p_asynchronous = TRUE` (i.e. asynchronous), no COMMIT is issued and the queue will be processed in a separate session (via DBMS_JOB) after the session has issued a COMMIT. If the session issues a ROLLBACK, the queue will not be processed. This is the recommended setting for calling push_queue from an application process.

```
begin
  clicksend_pkg.send_xxx(...);
  clicksend_pkg.push_queue;
end;
```

## PROCEDURE create_job ##

Create a scheduler job to periodically call [`push_queue`](#procedure-push_queue). It takes one parameter:

* **p_repeat_interval** - Override the default frequency for the job. The default frequency is every 5 minutes.

> NOTE: if you decide to not create a job to periodically call [`push_queue`](#procedure-push_queue), you must call it in your code every time you send a message.

```
exec clicksend_pkg.create_job (p_repeat_interval => 'FREQ=MINUTELY;INTERVAL=10;');
```

## PROCEDURE drop_job ##

Drop the scheduler job which calls [`push_queue`](#procedure-push_queue).

```
exec clicksend_pkg.drop_job;
```

## PROCEDURE purge_logs ##

Delete `clicksend_msg_log` where `requested_ts` is older than the selected retention period. Issues a COMMIT.

* **p_log_retention_days** - override the default log retention period (number of days); if not set, the current setting is used; if that's not set, the default is 30 days.

```
exec clicksend_pkg.purge_logs (p_log_retention_days => 25);
```

## PROCEDURE create_purge_job ##

Create a job to periodically call [`purge_logs`](#procedure-purge_logs). Default is to run every Sunday at 12am.

```
exec clicksend_pkg.create_purge_job (p_repeat_interval => 'FREQ=DAILY;BYHOUR=0;');
```

## PROCEDURE drop_purge_job ##

Drop the job that calls [`purge_logs`](#procedure-purge_logs).

```
exec clicksend_pkg.drop_purge_job;
```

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
* **p_prod_instance_name** - database name to be considered as your "production" environment
* **p_non_prod_recipient** - recipient mobile number for all test mobiles (i.e. those sent from any database OTHER than your "production" environment)

Set your clicksend parameters (required):
```
begin
  clicksend_pkg.init
    (p_clicksend_username   => '...your Clicksend username...'
    ,p_clicksend_secret_key => '...your Clicksend API key...');
end;
```

Set up for Method 1 (Oracle Wallet)
```
begin
  clicksend_pkg.init
    (p_wallet_path     => '...your wallet path...'
    ,p_wallet_password => '...your wallet password...');
end;
```

Set up for Method 2 (Reverse Proxy)
```
begin
  clicksend_pkg.init
    (p_api_url => 'http://api.mydomain.com/clicksend/v3/');
end;
```

Set defaults for [`send_voice`](#procedure-send_voice):
```
begin
  clicksend_pkg.init
    (p_default_voice_lang   => 'en-us'
    ,p_default_voice_gender => 'female');
end;
```