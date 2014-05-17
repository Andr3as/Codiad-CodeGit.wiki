#Configuration
Q: I want to add a general config for every repository like http.sslVerify = false?  
A: Add your config to config.php  
(A: Or use [Codiad-Terminal](https://github.com/Fluidbyte/Codiad-Terminal) to edit your git config)

#Problems
Q: Why does I always get the response "Failed to change permissions of shell.sh"?  
A: shell.sh has to be executable. The script tries to make it executable if it is not. But if it fails, you have to do this.