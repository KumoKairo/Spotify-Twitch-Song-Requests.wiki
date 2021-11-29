### Connecting to Spotify

What are we doing - creating a "test" app for ourselves that we use to connect to Spotify API. Why can't we use some pre-created app and just connect through it? Because it will require the app author to maintain the whole backend (AKA servers) infrastructure which usually costs money. Test apps can be installed 
There's a "Client Secret" value that is hidden by default and it should be treated as a password. There's a reason it's hidden by default. We are going to save everything that is required to the Environment Variables. It's a relatively easy, but safe way to store private information like secrets or tokens

1. Go to Spotify for Developers https://developer.spotify.com/dashboard/ , Login and accept the terms of the agreement (this app fully complies with the agreement, but be sure to double check the papers before you accept it).
2. Click "CREATE AN APP"
3. Type any name and description, double check the agreements one more time
4. Click "CREATE"
5. You will be redirected to the APP page. You will need two things from that page, so keep it open for now
6. Press "WIN" button on your keyboard, or click the "Start" menu manually
7. Start typing "env", and the first thing that comes up in the search will be "Edit the system environment variables". Press Enter to open that
8. Click "Environment Variables..." button
9. On "User variables for ..." tab, click "New..." button
10. For "Variable name:" type `SPOTIFY_CLIENT_ID`
11. For "Variable value:" copy "Client ID" value from the Dashboard
12. Press OK and you will be redirected back to "Environment Variables" window
13. Repeat step 9 to create a new Environment variable
14. For "Variable name:" type `SPOTIFY_CLIENT_SECRET`
15. For "Variable value:" press "SHOW CLIENT SECRET" on the Dashboard and copy the shown value
16. Press OK
17. Now let's go back to Spotify app dashboard. Click EDIT and scroll to "Redirect URIs".
18. Type `http://localhost:8888/callback` and click ADD button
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