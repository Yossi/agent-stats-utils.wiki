Statfixer uses headless Chrome to automatically upload another (duplicate, mostly) data point so that the time stamp is updated. You need to run this once on a machine with a graphical interface so you can navigate through Google's sign in page and end up with a signed in browser profile (in profile/) that you then upload to your server where this will run headless. This should go without saying, but I'm saying it anyway, YOU NEED TO PROTECT profile/ VERY WELL. If anyone gets a copy of it, they get access to your google account. 2FA will not save your butt here.

You need to have Chrome installed (I'll get into how to have that on a headless machine later) and chromedriver. Get chromedriver for your OS here https://sites.google.com/a/chromium.org/chromedriver/downloads

On Ubuntu 16.04 this looks like running the following in the directory where statsfixer will run:
```
sudo apt install unzip
wget https://chromedriver.storage.googleapis.com/$(curl https://chromedriver.storage.googleapis.com/LATEST_RELEASE)/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
```
Edit to match your OS and arch. Or do it manually.

Now and then as Chrome updates itself, chromedriver will fall far enough out of date that it no longer works with the Chrome version you have. You will then need to download the latest chromedriver again from the link above.

Create and activate a virtualenv to run this in (or use the one you setup earlier, if you want to run in the same place)
```
virtualenv -p python3 venv
source venv/bin/activate
pip install selenium
```

First run a window will appear with a google login screen. Make sure you do this first run in a place where you will actually see this window. Get through that until you wind up on the agent-stats site, then hop back over to the command line where the script is waiting for you to hit enter and do that.

You can verify that the script really did something by visiting https://www.agent-stats.com/export.php and checking the very last (most recent) row in the table there. It should be an exact copy of the row immediately above it (+1 AP) and the last column should say "statfixer".

All subsequent runs should run all the way through without any input needed from you so long as the browser profile created during the first run is found. It's possible the cookie in there will expire eventually, I don't know.

When you move to running this on a headless server, you need to bring this profile/ folder along with you too.

***
How to get Chrome on headless server:
```
curl -sS -o - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add
sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
sudo apt update
sudo apt -y install google-chrome-stable
```
This last command installs a crap ton of stuff. Like 100MB of stuff.

from https://gist.github.com/ziadoz/3e8ab7e944d02fe872c3454d17af31a5 more or less

TODO: explain what time to run this and why