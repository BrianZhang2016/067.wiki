1. Obtain aws account
2. Setup github in console
3. Setup enviornment in console, install pip and other things
4. Build service file
5. Set up nginx
6. instal gunicorn
7. test python in browser
8. test gunicorn in browser
9. build gunicorn and nginx configuration files
10. enable service permanently
11. register a IP address to a domain
12. port forward from internal host to internet

Each week on Thursday, we will push 8pm to make sure it is deployed at 9pm, make sure everything is ready for Friday.

**We will redeploy our website each week on Friday to ensure the most recent version of the site is uploaded.
backup deployer: stanley
1. make changes to website
2. commit and push
3. choose deployment plan path from console

Verified by: Leo Sun, Brian Zhang, Zach Ye, Stanley Yan

Backup: Brian Zhang, Zach Ye, Stanley Yan, 

Update procedure:
log in ssh, choose 067 directory, git pull, sudo systemctl restart homesite.service
