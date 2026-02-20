PropertyManager — AWS Ubuntu Deployment Guide
=============================================

This guide covers deploying the server on an AWS EC2 instance running Ubuntu.
For a local Windows/WSL2 setup, see README.txt instead.


1. LAUNCH AN EC2 INSTANCE
--------------------------
a. In the AWS Console, go to EC2 → Launch Instance.

b. Choose:
     Name:          property-manager (or anything you like)
     AMI:           Ubuntu Server 22.04 LTS (64-bit x86)
     Instance type: t3.micro (free-tier eligible; upgrade if needed)

c. Key pair — create or select an existing .pem key pair.
   Save the .pem file somewhere safe; you need it to SSH in.

d. Network settings → Edit:
     - Keep the default VPC and subnet.
     - "Allow SSH traffic from" → My IP  (so only you can SSH in)
     - Check "Allow HTTP traffic from the internet" if you want port 80 later.
     - Leave everything else as-is for now; port 3001 is opened in step 4.

e. Storage: 8 GB (default) is fine for a small deployment.

f. Click Launch Instance.


2. CONNECT VIA SSH
------------------
Once the instance state is "Running", find its Public IPv4 address in the
EC2 console. Then from your local terminal (Mac/Linux/WSL):

     chmod 400 /path/to/your-key.pem
     ssh -i /path/to/your-key.pem ubuntu@<EC2-Public-IP>

On Windows without WSL, use PuTTY or Windows Terminal with OpenSSH:
     ssh -i C:\path\to\your-key.pem ubuntu@<EC2-Public-IP>


3. INSTALL NODE.JS AND BUILD TOOLS ON THE SERVER
--------------------------------------------------
Run these commands inside the SSH session:

     sudo apt-get update
     sudo apt-get install -y build-essential python3
     curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
     sudo apt-get install -y nodejs

Verify:
     node --version    # should print v18.x.x or newer
     npm --version

NOTE: build-essential (gcc, g++, make) and python3 are required to compile
the native addons used by this app (better-sqlite3 and bcrypt). Without them,
npm install will hang or fail. The compilation step takes 2-4 minutes on a
small instance — a repeating spinner is normal during this time.


4. OPEN PORT 3001 IN THE SECURITY GROUP (AWS FIREWALL)
-------------------------------------------------------
AWS blocks all inbound traffic by default. You must add an inbound rule.

a. In the EC2 console, select your instance.
b. Click the "Security" tab → click the Security Group link.
c. Click "Edit inbound rules" → "Add rule":
     Type:        Custom TCP
     Port range:  3001
     Source:      0.0.0.0/0   (all internet)
                  — or restrict to your office/home IP for tighter security.
d. Click Save rules.

No action needed on the Ubuntu OS firewall (ufw is inactive by default on
AWS Ubuntu AMIs; the Security Group is the firewall).


5. UPLOAD THE RELEASE FOLDER
------------------------------
From your local machine (where you have the 'release' folder), run scp to
copy the folder to the server. Replace the placeholders accordingly.

Mac/Linux/WSL:
     scp -i /path/to/your-key.pem -r /path/to/release ubuntu@<EC2-Public-IP>:~/

Windows PowerShell:
     scp -i C:\path\to\your-key.pem -r C:\path\to\release ubuntu@<EC2-Public-IP>:~/

This copies the entire 'release' folder into the ubuntu home directory (~/).


6. INSTALL DEPENDENCIES
------------------------
Back in the SSH session:

     cd ~/release/server
     npm install


7. (OPTIONAL) EDIT CONFIGURATION
----------------------------------
     nano ~/release/server/.env

Defaults that work out of the box:
     PORT=3001
     HOST=0.0.0.0
     JWT_SECRET=<change this to a long random string for production>
     JWT_EXPIRES_IN=7d

Change JWT_SECRET to a long random string before going live.
Save and exit: Ctrl+O, Enter, Ctrl+X.


8. START THE SERVER
--------------------
     cd ~/release/server
     node index.js

The app is now reachable at:
     http://<EC2-Public-IP>:3001

Test it from any browser or device — no extra port-forwarding is needed
because the Security Group handles access directly on the public IP.


9. KEEP IT RUNNING WITH PM2
-----------------------------
When you close the SSH session the process stops. Use pm2 to keep it running:

     sudo npm install -g pm2
     cd ~/release/server
     pm2 start index.js --name property-manager
     pm2 save
     pm2 startup

Run the command that pm2 startup prints (it looks like "sudo env PATH=..."),
then close and reopen the SSH session to confirm the server is still up.

Useful pm2 commands:
     pm2 status                          # check running processes
     pm2 logs property-manager           # tail the server logs
     pm2 restart property-manager        # restart after a config change
     pm2 stop property-manager           # stop the server


10. UPDATES — REPLACING FILES
------------------------------
To deploy a new build:

a. Upload the new release folder with scp (same command as step 5).
b. Re-run npm install if dependencies changed:
     cd ~/release/server && npm install
c. Restart the server:
     pm2 restart property-manager


FOLDER STRUCTURE ON THE SERVER
--------------------------------
~/release/
  server/         <- Express API server
  client/dist/    <- Built web app (served by the server)
  README.txt      <- General setup notes
  README-AWS.txt  <- This file

Data folders created automatically on first run:
  ~/release/server/data/app.db    <- SQLite database
  ~/release/server/uploads/       <- Uploaded photos

Back these two folders up regularly if the data matters.
