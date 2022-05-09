This is required after the end of May 2022 due to a change in google policy.
It is also required after commit ee31b84 where the legacy email code was dropped in favor of the OAuth thing.

[If you already have an existing setup, open secrets.py and delete the gmail_pwd line. Also, rename gmail_user to gmail_sender]

You will need to setup an app on the Google Developer Console.
1. Login to the Google account that will be doing the sending
1. Go to https://console.developers.google.com/start/api?id=gmail  
    (This will try to go to the Gmail scope but there are so many hoops to hop through first that it may forget that bit before you get to it.)
1. Click My Project drop list, top left-ish. 
1. Click New Project. 
1. Give it a project name that makes sense. 
1. Click Create.  
    There will be a notifications pop-up telling you that you just created a project. 
1. Click Select Project there. 
1. Click outside the notification pop-up to clear it, then click Next.  
    It will say You are about to enable 'Gmail API'. 
1. Click Enable.
1. Click the hamburger button top left. 
1. Mouse down to APIs & Services and then click Credentials. 
1. Click +Create Credentials near the top.
1. Choose OAuth Client ID.  
    Instead of letting you do that, Google will kvetch at you that you need to "configure your consent screen" first. 
1. Click that button.  
    There will be 2 radio buttons: Internal and External. But actually, just kidding, you aren't allowed to choose Internal.
1. Choose External and click Create.  
    You now have a form with only 3 required fields. 
1. Put in an app name, a user support email (will probably auto-populate), and near the bottom another (same) (not auto-populated) email address. 
1. Click Save and Continue.
1. Click Add or Remove Scopes. 
1. In the Filter box type gmail.send  
    It will find just one scope matching that. 
1. Check the box next to it and click Update. 
1. Scroll down and click Save and Continue. 
1. Click +Add Users. 
1. Type in the email address of the account that will be doing the sending. 
1. Click Add. 
1. Click Save and Continue.  
    Review the page shown to make sure things look sane(-ish).
1. Click Credentials on the left.  
    We are now back where we were before it threw a tantrum. 
1. Click +Create Credentials. 
1. Choose OAuth Client ID. 
1. Choose Desktop App from the dropdown. 
1. For name, put agent-stats-util.  
    (I'm pretty sure it needs to be that exactly. If you put something else and it turns out it should have been agent-stats-util, you can edit util.py on or around line 78 to match what you actually wrote here.) 
1. Click Create. 
1. Click Download JSON.  
    If you accidentally dismissed the pop-up you can still click the download icon in the middle right.

Take the json file that was just downloaded, put it in the same folder as agentstats.py and the rest and rename it client_secret.json

The first time you run the script where it tries to send email it will attempt to do the OAuth dance. If you are on a device with a browser it will open and when you login with the sending account it will finish up the OAuth thing fairly quick. If your device doesn't have a browser (like a server) you will need to run python util.py one time to start the OAuth dance. The script will give you a url that you need to visit from any device that does have a browser. The browser part will involve an obstacle course where Google repeatedly warns you that you have encountered an unverified app and goes out of its way to trick you into not allowing this. Completing the browser part of the dance successfully will give you a code that you copy back to the script. The script now leaves a file named gmail-python-email-send.json in the directory with everything else. It is fine to copy this file around to another device as needed when you, for example, want to move your setup from your laptop to your server.
