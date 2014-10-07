# Prerequisite packages

Please make sure you have the latest version of the following two packages installed on your OS:
* git _(to download the picoTCP repository)_
* check _(to run the unit tests)_

e.g. for Ubuntu 14.04:
```
sudo apt-get install git
sudo apt-get install check
```

# Building picoTCP

The picoTCP source code is hosted on GitHub at https://github.com/tass-belgium/picotcp. The easiest way to get a hold of a copy is to use Git and make a clone. To install all requirements check out the following subsection that matches with the OS/distribution you want to use during development with picoTCP.


Set your credentials if this is your first time using git:   
```
$git config --global user.name "John Doe"
$git config --global user.email johndoe@example.com
```
Make an account on GitHub.com (and add your public key to your profile). You can generate a public/private key pair with **$ssh-keygen**.             
Download the source code:    
``` 
$git clone git@github.com:tass-belgium/picotcp.git
```
Compile picoTCP:
```
$make
```   
You should now have the picoTCP library **(libpicotcp.a)** statically compiled for your own machine’s architecture under **picotcp/build/lib**.      
 