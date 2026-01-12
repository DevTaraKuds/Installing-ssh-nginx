# Installing-ssh-nginx
Step by step guide installation for OpenSSh and Nginx


SSH Installation:
● Update your package list:
 $ sudo apt update

● Install the OpenSSH server
 $ sudo apt install openssh-server -y

● Start the SSH service:
 $ sudo systemctl start ssh

● Enable SSH to start on boot:
 $ sudo systemctl enable ssh

● Check the status of SSH: Verify that the SSH service is running:
 $ sudo systemctl status ssh
 
>>>>>>>>> Download Nginx:

Step 1: Download the Nginx Package

First, you need to download the specific .deb package for Nginx. Open your terminal and use
wget to download it:

 $ wget http://nginx.org/download/nginx-1.15.5.tar.gz

Step 2: Install Required Dependencies
Before installing Nginx, ensure you have the necessary dependencies installed. Run the following command:

 $ sudo apt update
 $ sudo apt install build-essential libpcre3 libpcre3-dev zlib1g zlib1g-dev libssl-dev

Step 3: Extract the Downloaded File
Once downloaded, extract the contents of the tarball:
 
 $ tar -zxvf nginx-1.15.5.tar.gz


Step 4: Compile and Install Nginx
Navigate to the extracted directory and compile Nginx:

$ cd nginx-1.15.5
./configure
make
sudo make install

Step 5: Start Nginx
You can now start Nginx with the following command:

 $ sudo /usr/local/nginx/sbin/nginx

Step 6: Check Nginx Status
To check if Nginx is running, you can use:

 $ sudo /usr/local/nginx/sbin/nginx -t

Step 7: Check the version of Nginx installed (Before patching)

 $ /usr/local/nginx/sbin/nginx -v
