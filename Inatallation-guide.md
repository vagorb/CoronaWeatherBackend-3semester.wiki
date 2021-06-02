## Set up AWS EC2 server

* Register yourself on AWS amazon
* Select your region (Europe (Stockholm)eu-north-1)
* Enter your AWS management console, select EC2
* Select INSTANCES, launch INSTANCES
* Select ubuntu Server 20.04 LTS
* Select free tier eligible INSTANCE type


## Configure INSTANCE details

* In the ADD STORAGE configuration change storage size to 25
* In the CONFIGURE SECURITY GROUP add rule for ALL TRAFFIC, the source is 0.0.0.0/0, ::/0
* In the REVIEW INSTANCE LAUNCH generate private key pair, select the newly generated key pair and launch the INSTANCE


## Connecting to server through putty

* Download AWS key pair
* Open it through puttyGen by importing the downloaded key
* Save private key in ppk format
* Open putty
* In the hostname type ubuntu@ec2-13-49-231-231.eu-north-1.compute.amazonaws.com

* In the SSH -> Auth -> Browse Choose your private key (ppk)
* Click open in the putty session


## EXTRA for part 2:

* if server is already configured you can use following ways to connect to it: 
* In putty: 
* In the ip/domain you can choose: ec2-13-49-231-231.eu-north-1.compute.amazonaws.com or ubuntu@ec2-13-49-231-231.eu-north-1.compute.amazonaws.com 
* or 13.49.231.231 or coronaweather.tk 
* In the SSH -> Auth -> Browse Choose your private key (ppk) 
* LOGIN AS : ubuntu


## Add other users to server

* Type: cd .ssh
* Add other ssh keys to your putty session ( Mentors keys and teammate generated keys )


## Edit the authorized keys

* Type: cd .ssh
* nano authorized_keys
* add all keys to file and save them


## Setting up the server

### Setting up general server settings

* Running command : htop will show you how much memory you have


## Add 2 GB of virtual memory

* Type: sudo fallocate -l 2G /swapfile
* Type: sudo chmod 600 /swapfile
* Type: sudo mkswap /swapfile
* Type: sudo swapon /swapfile
* Type: sudo swapon -show
* Type: echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
* Run htop command again to see that you have succesfully added 2GB of virtual memory


## Install dependencies

* Type: sudo apt-get update
* Type: sudo apt-get upgrade
* Type: sudo apt-get install openjdk-11-jre openjdk-11-jdk


* Create .gitlab-ci.yml for backend repository

Its configuration could be found in .gitlab-ci.yml file Backend ci-file

Most important thing is to write your tags and replace names of files with your file names


## Install Gitlab Runner for backend

* Go back to your putty session and type following commands

* curl -LJO https://gitlab-runner-downloads.s3.amazonaws.com/latest/deb/gitlab-runner_runner_amd64.deb

* sudo dpkg -i gitlab-runner_amd64.deb
* gitlab runner registration
* Type: sudo gitlab-runner register


You can find the info used below in gitlab-> settings-> CI/CD-> Runners


* Type: https://gitlab.cs.ttu.ee/

* In enter the token section type: 9FVsyHqjdvGJWjqryA1g
* In tags type: Forecast ( We specify them in gitlab-ci.yml file )
* In next section type: shell


## Fix gitlab runner default bugs

* Type: sudo su gitlab-runner
* Type : nano /home/gitlab-runner/.bash_logout
* Comment out the code in this file
* Exit file
* Type : exit


## Start the runner

* Type : sudo service gitlab-runner start
* Type : sudo service gitlab-runner status
* Push backend


## Test jar file

* Type: sudo su gitlab-runner
* Type : cd /home/gitlab-runner/
* Type : cd api-deployment/
* Type : ls -la


* Jar file below could be find in your project backend repository->gradle->build->libs->jar file


* Type: java -jar backend-0.0.1-SNAPSHOT.jar
* Type: exit


## Creating service which will run our jar file

* Type: cd /etc/systemd/system/
* Type: sudo touch forecast.service
* Type: sudo nano forecast.service


File content should look like this :

[Unit] 
Description=dashboard forecast service 
After=network.target  

[Service] 
Type=simple 
User=gitlab-runner 
WorkingDirectory=/home/gitlab-runner/api-deployment 
ExecStart=/usr/bin/java -jar backend-0.0.1-SNAPSHOT.jar 
Restart=on-abort 

[Install] 
WantedBy=multi-user.target


Run created service file

* Type: sudo systemctl daemon-reload
* Type: sudo systemctl enable forecast
* Type: sudo service forecast restart
* Type: sudo service forecast status


##  Allow to run service without password

* Type: sudo visudo
* Add to the end of the file following line : gitlab-runner ALL = NOPASSWD: /usr/sbin/service forecast *
* exit file


## Create gitlab-ci.yml for Frontend

* in package.json file replace "build" line with: "build": "ng build —prod",
* Its configuration could be found in .gitlab-ci.yml file in the frontend repository Frontend gitlab-ci file

* Most important thing is to write your tags and replace names of files with your file names


# Front-end configuration

## Install node and nginx

* Type: sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
* Type: sudo apt-get install -y nodejs
* Type: sudo apt-get install nginx


## Configure nginx

* Type: cd /etc/nginx/sites-available/
* Type: sudo cp default Forecast
* Type: sudo service nginx restart
* Type: cd ..
* Type: cd sites-enabled/
* Type: sudo ln -s  /etc/nginx/sites-available/Forecast  /etc/nginx/sites-enabled/
* Type: sudo rm default
* Type: sudo nano Forecast


* File should look like this:

server { 
listen 80 default_server; 
listen [::]:80 default_server; 

root /var/www/front-deployment;

location / { 
index index.html index.htm; 
if (!-e $request_filename){ 
rewrite ^(.*)$ /index.html break; 
} 
}

location /api/ { 
proxy_pass http://localhost:8080; 
}

}


* Exit file
* Type: sudo service nginx restart


## Register gitlab-runner for frontend

* Type:sudo gitlab-runner register
* Type: https://gitlab.cs.ttu.ee/

* Type: Pwy8Y9yYStxVZMS3jzXR
* Tags type: Forecast
* Type: shell


## Display Frontend

* Type: cd /var/www/
* Type: sudo ln -s /home/gitlab-runner/front-deployment/ /var/www/front-deployment
* sudo service nginx restart


### Domain setup

## Register on freenom.com
* Type in the domain name you want : coronaweather
* Get a tk or ml version of it for free
* Select the period for the free subscription
* Enter AWS management console, select  Route53
* Create a hosted zone
* Type the domain name : coronaweather.tk
* In the AWS copy the given VALUE/ROUTE traffics
* In freenom.com go to management tools -> Nameservers , select custom name servers
* Put in the copied VALUE/ROUTE in the custom name servers
* In AWS click CREATE RECORD, Routing policy : Simple routing
* Define simple record, VALUE/ROUTE traffic to IP address or another value depending on the record type and insert the public IPv4 of your server (13.49.231.231)


## Secure the domain

* Go to your putty session
* Type: cd
* Type: sudo add-apt-repository ppa:certbot/certbot
* Type: sudo apt install certbot python3-certbot-nginx
* Type: sudo certbot --nginx
* Enter your email (optionally)
* Type: A (agree)
* Type: N (no)
* In "enter your domain" section type: coronaweather.tk
* Type: 2