This is required after the end of May 2022 due to a change in google policy.
it is also required after commit ee31b84 where the legacy email code was dropped in favor of oauth thing.

[if you already have an existing setup, open secrets.py and delete the gmail_pwd line. also, rename gmail_user to gmail_sender]

you will need to setup an app on the google developer console.
login to the google account that will be doing the sending, then go to
https://console.developers.google.com/start/api?id=gmail  
(this will try to go to the gmail scope but there are so many hoops to hop through first that it may forget that bit before you get to it.)
click My Project drop list, top left. then click New Project. give it a project name that makes sense. click Create. there will be a notifications popup telling you you just created a project. click Select Project there. click outside the notification pop up to clear it, then click Next. it will say You are about to enable 'Gmail API'. click Enable.
click the hamburger button top left. mouse down to APIs & Services and then click Credentials. click + Create Credentials near the top and choose OAuth Client ID. instead of letting you do that, google will kvetch at you that you need to "configure your consent screen" first. click that button. there will be 2 radio buttons: internal and external. but actually, just kidding, you aren't allowed to choose internal.
choose External and click Create. you now have a form with only 3 required fields. put in an app name, a user support email (will probably auto populate), and near the bottom, another (same) (not autopopulated) email address. click Save and Continue.
click Add or Remove Scopes. in the Filter box type gmail.send it will find just one scope matching that. check the box next to it and click Update. scroll down and click Save and Continue. click + Add Users. type in the email address of the account that will be doing the sending, click Add. click Save and Continue. review the page shown to make sure things look sane(-ish).
click Credentials on the left. we are now back where we were before it threw a tantrum. click + Create Credentials. choose OAuth Client ID. choose Desktop App from the dropdown. in name, put agent-stats-util. (im pretty sure it needs to be that exactly. if you put something else and it turns out it should have been agent-stats-util, you can edit util.py on or around line 78 to match what you actually wrote here.) click Create. click Download JSON. if you accidentally dismissed the popup you can still click the download icon in the middle right.

take the json file that was just downloaded, put it in the same folder as agentstats.py and the rest and rename it client_secret.json

the first time you run the script where it tries to send email it will attempt to do the OAuth dance. if you are on a device with a browser it will open and when you login as the sending account it will finish up the oauth thing fairly quick. if your device doesnt have a browser (like a server) you will need to run python util.py one time to start the oauth dance. the script will give you a url that you need to visit from any device that does have a browser. completing the browser part of the dance will give you a code that you copy back to the script. either way the script now leaves a file named gmail-python-email-send.json in the directory with everything else. it is fine to copy this file around to another device as needed when you, for example, want to move your setup from your laptop to your server.
