This page is out of date a little. It's only retained here for archive purposes. Please use the page with instructions for the newest OS.

### On a fresh ubuntu 14.04 install this is what you need to do.  
Should not be difficult to adapt to whatever it is you are running.

Install some stuff
```
sudo apt-get install mysql-server git python-virtualenv libfontconfig -y
```

Get the code on to your server
```
git clone https://github.com/Yossi/agent-stats-utils.git
cd agent-stats-utils
```

Say you created a root user when you installed MySQL.
Sign in as root. This will drop you into the mysql commandline. Just roll with it.
```
mysql -u root -p
```
Create a user named "user" with password "password" (you need to remember what user/pass you actually set here and change it in secrets.py later) and a db named agent_stats 
```sql
create user 'user'@'localhost' identified by 'password';
create database agent_stats;
```
Give your new user permission to use this new db. (and exit mysql commandline)
```sql
grant all on agent_stats.* to 'user'@'localhost';
exit
```
Import the tables set out in schema.sql. This will wipe out any existing tables if you already have a database named agent_stats. Note: user here should be the user you created earlier.
```
mysql -u user -p agent_stats < schema.sql
```

Visit https://www.agent-stats.com/preferences.php and create a free API key. You will need this in secrets.py
Make a copy of the secrets file and edit it. If you don't know how to use nano just use vi :D
```
cp secrets.py.example secrets.py
nano secrets.py
```

Make a python virtualenv (so that you're using python3.* not the default python2.*), activate it and install the required python modules
```
virtualenv -p /usr/bin/python3 venv
source venv/bin/activate
pip install -r requirements.txt
```

Note: snarf can take a very long time if you have groups with thousands of agents. On the order of 15-20 minutes for 10,000 agents. Just be patient.
```
python agent_stats.py snarf
```


How to make cron and virtualenv play nice http://stackoverflow.com/questions/3287038/cron-and-virtualenv

***
###sample crontab entries
every day at 2am and 2pm snarf and email me if there are results  
```
0 2,14 * * * cd /home/ubuntu/agentstats && /home/ubuntu/agent-stats-utils/venv/bin/python /home/ubuntu/agent-stats-utils/agent_stats.py snarf -m me@gmail.com -s "snarf results"
```
every day at 6pm, check if there are pending agents and notify me, you and other_admin
```
0 18 * * * cd /home/ubuntu/agentstats && /home/ubuntu/agent-stats-utils/venv/bin/python /home/ubuntu/agent-stats-utils/agent_stats.py check_for_applicants --group 'your group' --subject 'Agents Pending' --mail me@gmail.com you@gmail.com other_admin@email.gov
```
every monday at noon email me the weekly results for the 'Bay Area X-Faction' group
```
0 12 * * 1 cd /home/ubuntu/agentstats && /home/ubuntu/agent-stats-utils/venv/bin/python /home/ubuntu/agent-stats-utils/agent_stats.py weekly --group 'Bay Area X-Faction' --mail me@gmail.com
```
at 6:01 am on the first of each month email me the top fifteen monthly results and attach a copy of the results in a txt attachment
```
1 6 1 * * cd /home/ubuntu/agentstats && /home/ubuntu/agent-stats-utils/venv/bin/python /home/ubuntu/agent-stats-utils/agent_stats.py monthly -n 15 --group 'Bay Area X-Faction' --mail me@gmail.com --attach
```