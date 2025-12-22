### Connecting to Spotify

What are we doing - creating a "test" app for ourselves that we use to connect to Spotify API. 

Why can't we use some pre-created app and just connect through it? Because it will require the app author to maintain the whole backend (AKA servers) infrastructure which usually costs money and can potentially leak sensitive information.

There's a "Client Secret" value that is hidden by default and it should be treated as a password. We are going to save everything that is required to the Environment Variables. It's a relatively easy but safe way to store private information like secrets, passwords or tokens.

* Go to Spotify for Developers https://developer.spotify.com/dashboard/, Login and accept the terms of the agreement (this app fully complies with the agreement, but be sure to double check the papers before you accept it).

* Click "CREATE AN APP"

![image](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/assets/2943071/29545029-4566-433d-9191-6d9adf349321)

* Type any name and description
* For redirect URI type `http://120.0.0.1:8888/callback`
* Check "Web API" option
* Double-check the Terms of Service and accept if you do
* Click "Save" button

![image](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/assets/2943071/683c786e-5321-48bb-b0ce-bf9716cf94b5)

* You will be redirected to the APP page. Click "Settings" at the top-right corner. You will need two things from that page, so keep it open for now.

![image](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/assets/2943071/9c2c9f1c-d626-415e-89ea-f6df35684f92)
![image](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/assets/2943071/53c89b80-3724-481d-9d08-9eed8bb43393)

* Press "WIN" button on your keyboard, or click the "Start" menu manually
* Start typing "env", and the first thing that comes up in the search will be "Edit the system environment variables". Press Enter to open that

[[images/spotify_004_env.PNG]]

* Click "Environment Variables..." button

[[images/spotify_005_env.PNG]]

* On "User variables for ..." tab, click "New..." button

[[images/spotify_006_env.PNG]]

* For "Variable name:" type `SPOTIFY_CLIENT_ID`
* For "Variable value:" copy "Client ID" value from the Spotify App Dashboard

[[images/spotify_007_env_clientid.PNG]]

* Press OK and you will be redirected back to "Environment Variables" window
* Repeat step 9 to create a new Environment variable
* For "Variable name:" type `SPOTIFY_CLIENT_SECRET`
* For "Variable value:" press "View client secret" on the Dashboard and copy the shown value

![image](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/assets/2943071/b788c179-42e9-4de1-9202-ff444d2bc847)

* Press OK. You should have both variables as your User variables for USERNAME

[[images/spotify_009_env_clientsecret.PNG]]

* Double check that Redirect URIs have the required value of `http://127.0.0.1:8888/callback`

![image](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/assets/2943071/01f07950-2aa5-44f7-ad6a-2a24b875de23)

You're done with Spotify connection. 

### Connecting Twitch

You can choose to either create a separate account for your songrequest bot, or connect with your main account. Check official Twitch guides to get more info https://dev.twitch.tv/docs/irc

1. Whatever you do, go with that user (as yourself, or as a separate account) to the helpful token generation page https://twitchtokengenerator.com/ , generate your tokens and leave the page open
2. Create a new environment variable (check previous SPOTIFY section for the steps)
3. For "Variable name:" type `TWITCH_OAUTH_TOKEN`
4. For "Variable value:" copy generated ACCESS TOKEN from step 1
[[images/twitch_001_token.PNG]]

### Adding automatic refunds **(OPTIONAL)**

To add automatic refunds, you will need to go through some additional steps.
1. Delete the currently existing reward - the bot will generate a new one. You can edit the details of this later.
2. Go to https://dev.twitch.tv/console/apps as the broadcasters account.
3. Register a new application, give it a name and set the callback URL to https://twitchapps.com/tokengen/. Leave the page open.
4. Copy the client id and go to https://twitchapps.com/tokengen/
5. Paste the client id in and set the scopes to channel:manage:redemptions
6. Create 2 new environment variables.
     1) For "Variable name:" type "TWITCH_OAUTH_TOKEN_REFUNDS"
        For "Variable value:" copy the generated token
     2) For "Variable name:" type "TWITCH_CLIENT_ID"
        For "Variable value:" copy the client id from the Twitch app page.
[[https://user-images.githubusercontent.com/21132799/166484156-75be1f33-f464-467e-ba62-4bb7cf2ede0f.png]]
[[https://user-images.githubusercontent.com/21132799/166483734-88894ede-8bdb-49d1-be37-e2fd61762691.png]]

**ITS IMPORTANT TO NOTE THAT THE CHATBOT FORMAT IS** `oauth:xxx` **WHILE THE REFUND FORMAT IS SIMPLY** `xxx`

Now close everything and log out of Windows to make sure new Environment Variables work (they should work right away, but better to make sure)

Log back in

### Final app setup and running

#### A few notes on connections
Being live doesn't matter - you can access your channel's chat even while not being live. 

Spotify app variant doesn't matter - it can run in a browser, as a standalone app or can even be running on a separate machine / phone / whatever.

Requests are added to the Spotify Queue and handled on Spotify's end. It has the same functionality as if you would add a song to the Queue yourself.

* Download the **latest** release from the releases page https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/releases/ (the file with numbers, not the Sources) and unzip it somewhere

[[images/app_001_download.PNG]]

* Open `spotipack_config.yaml` file with a Notepad or any other text editor (you can enable YAML syntax highlighting by opening it in some programming environment like Notepad++ or VSCode)

[[images/app_002_settings.PNG]]

* Replace `user_name` with the name of the user you are connecting as
* Replace `channel_name` with the name of the channel this bot will run

[[images/app_003_settings.PNG]]

* Open Command Prompt app by searching for "term" in the Windows search menu

[[images/app_004_term.PNG]]

* Drag the *run.cmd* file into the Command Prompt

[[images/app_005_run_cmd.PNG]]

* Press Enter. New command prompt window will open and you will see a web page with connection info. Click AGREE - this will send all of the required Spotify tokens to the app

[[images/app_006_connect.PNG]]
[[images/app_007_connect_success.PNG]]

* Leave the Command Prompt window open - this is THE app that is running and handling everything. To close it either close the Command Prompt window or press Ctrl+C. To run it again, drag the *run.cmd* file into it again and press Enter.

* At this point, app is setup to be used by `!songrequest` command. There's one more step you need to do before setting it up as a Channel Points redemption

### Channel points redemption

* First, set `logs` setting in the `spotipack_config.yaml` to `TRUE` and **RESTART** the app

* Go to your channel settings and add a Song Request redemption with any name and description.

* Go to your channel and redeem that redemption

[[images/app_008_redemption_chat.PNG]]

* You will see a message with `Reward ID: xxx-xxx-xxx-xxx` in the app console. Copy that ID without spaces. Yours will be different from the screenshot

[[images/app_009_reward_id.PNG]]

* Paste it into the `custom_reward_id` field of the `spotipack_config.yaml` file

* Change `usage_type` to `channel_points`

[[images/app_010_settings_points.PNG]]

* Save and **RESTART** the app

* You are done

#### CHANNEL POINT REDEMPTION SUPPORTS SONG NAMES ALONG WITH URLS. 

That is, if a user posts a song name in the Song Request reward window, app will try to search for it on Spotify and will pick the first result, if it's available. URLs work too.

### Bits

You can set `usage_type` to `bits` and set appropriate amount of bits required to trigger a song request by changing `minimum_requred_bits` value (which is 1 by default). Song request will work for **any** value that is greater than or equal to that value.

If a user cheers with a spotify Share URL somewhere in the message, app will try to add it to the queue. Any other words or emotes are ignored. Song will be added as long as there's a Share URL somewhere in the Cheer message

### `!song` command

This app also comes with a `!song` command that displays currently playing song. It's enabled by default, but you can disable it by setting `use_song_command` settings to `FALSE` and **RESTARTING** the app