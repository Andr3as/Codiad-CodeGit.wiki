# Use SSH Keys For Authentication
1. `sudo -Hu apache ssh-keygen -t rsa`  
i. You may have to change `apache` with your webserver user
2. `sudo cat /var/www/.ssh/id_rsa.pub`
3. Add your key to [Github](https://github.com/settings/ssh)
4. Test your connection: `sudo -Hu apache ssh -T git@github.com`
5. Use it...  
(For more details: Check [Github Help](https://help.github.com/articles/generating-ssh-keys) and [this](https://gist.github.com/nichtich/5290675#generate-a-deploy-key-for-apache-user))

# Configuration
Q: I want to add a general config for every repository like http.sslVerify = false?  
A: Add your config to config.php  
(A: Or use [Codiad-Terminal](https://github.com/Fluidbyte/Codiad-Terminal) to edit your git config)

# Problems
##### Q: Why does I always get the response "Failed to change permissions of shell program"?  
A: expect.sh has to be executable. The script tries to make it executable if it is not. But if it fails, you have to do this.

##### Q: What does "Please install shell program!" mean?  
A: To handle authentication processes CodeGit depends either on [Expect (Shell)](http://expect.sourceforge.net/) 
or [Pexpect (Python)](https://github.com/pexpect/pexpect). Check if one of them is installed and if the config in `config.php` is correct. See next question for additional informations.

##### Q: I installed `pexpect` but I still get the message "Please install shell program!"
A: You may need to install `pexpect` with your webserver user (`apache`, `www-data`, ...)  
`sudo -Hu apache pip install pexpect`

##### Q: Commit messages with non-latin characters get escaped or removed?  
A: Config apache to use the system default locale as LANG environment variable.
- For debian: Uncomment `#. /etc/default/locale` in `/etc/apache2/envvars`