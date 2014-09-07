I run a FreeBSD box. Needless to say I ran into a few issues getting this to work because some of the executable files were hard coded locations.
****
###FreeBSD 9.2

Fix for Git not found error. Tell PHP where it is located.
Add this line to config.php in CodeGit

    putenv("PATH=" .$_ENV["PATH"]. ':/usr/local/bin');


Fix for Git commands not working. Give Shell.sh a proper location for an installed shell.
edit the shebang line in shell.sh

    #!/bin/sh

Fix for Git Commit/Push/Pull commands not working as intended.
edit the expect executable path in shell.sh. 
    
    /usr/local/bin/expect

The other major hurdle in FreeBSD is the apache user 'www' has no home directory or no login shell. This needed to be changed to /bin/sh login shell (so 'www' user can execute shell.sh
) and a home directory of your choice so you can generate a rsa key to use with github if you want to clone/push/pull. Of course permissions need to be appropriate for 'www' user.

Some of these fixes could easily be fixed in the code. While the other information would be useful in an installation guide for FreeBSD or any other OS that doesn't follow debian guidelines. Hope this helps someone. Sorry if this was not the correct place to post this.