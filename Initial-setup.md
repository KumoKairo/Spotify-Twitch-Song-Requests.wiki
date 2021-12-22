### Connecting to Spotify

What are we doing - creating a "test" app for ourselves that we use to connect to Spotify API. 

Why can't we use some pre-created app and just connect through it? Because it will require the app author to maintain the whole backend (AKA servers) infrastructure which usually costs money.

There's a "Client Secret" value that is hidden by default and it should be treated as a password. We are going to save everything that is required to the Environment Variables. It's a relatively easy but safe way to store private information like secrets, passwords or tokens

* Go to Spotify for Developers https://developer.spotify.com/dashboard/, Login and accept the terms of the agreement (this app fully complies with the agreement, but be sure to double check the papers before you accept it).

[[images/spotify_001_login.PNG]]

* Click "CREATE AN APP"

[[images/spotify_002_create.PNG]]

* Type any name and description, double check the agreements one more time and click CREATE

[[images/spotify_003_create.PNG]]

* You will be redirected to the APP page. You will need two things from that page, so keep it open for now

[[images/spotify_003_01_id_secret.PNG]]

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
* For "Variable value:" press "SHOW CLIENT SECRET" on the Dashboard and copy the shown value

[[images/spotify_008_env_clientsecret.PNG]]
[[images/spotify_009_env_clientsecret.PNG]]
* Press OK. You should have both variables as your User variables for USERNAME

[[images/spotify_009_env_clientsecret.PNG]]

* Now let's go back to Spotify app dashboard. Click EDIT SETTINGS and scroll to "Redirect URIs".
* Type `http://localhost:8888/callback` and click ADD button

[[images/spotify_011_redirect.PNG]]

You're done with Spotify connection. 

### Connecting Twitch
You can choose to either create a separate account for your songrequest bot, or connect with your main account. Check official Twitch guides to get more info https://dev.twitch.tv/docs/irc

1. Whatever you do, go with that user (as yourself, or as a separate account) to the helpful token generation page https://twitchapps.com/tmi/ , click Connect and leave the page open
2. Create a new environment variable (check previous section on the steps)
3. For "Variable name:" type `TWITCH_OAUTH_TOKEN`
4. For "Variable value:" copy generated token from step 1

Now close everything and log out of Windows to make sure new Environment Variables work (they should work right away, but better to make sure)

Log back in

### Final app setup and running

1. Download the latest release from the releases page https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/releases/ (the file with numbers, not the Sources) and unzip it somewhere
2. Open `spotipack_config.yaml` file with a Notepad
3. Replace `user_name` with the name of the user you are connecting as
4. Replace `channel_name` with the name of the channel this bot will run
5. Click the "run.cmd" file to run the app automatically. Windows will most likely show a message with "developer not identified", so either say "I want to run this anyway", or just run the app manually using the Command Prompt program (the file only has one line `node/node.exe index.js` that has to be run from that `dist` folder you have unzipped earlier)
6. If previous steps with environment variables were completed correctly, you will see a browser page open up automatically. First time you do this, it will show Spotify connection page where you decide to grant access to your app. Click allow. It will redirect to the plaintext page saying "Tokens refreshed successfully. You can close this tab". So you can go ahead and close this tab. The tab will open every time you run your app. But you will only have to connect and grant access only once. If the plaintext page says that something went wrong, you are most likely messed up the step with Environment Variables