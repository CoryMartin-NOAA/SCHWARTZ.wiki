Instructions on setting up a tunnel and using it to edit/work in VSCode but on Hera from your local machine.

# Windows

"`<MYPORT>`" is your assigned Hera tunnel port
"`<USERNAME>`" is your NOAA username

1. Open Powershell
2. `ssh -m hmac-sha2-512-etm@openssh.com -L<MYPORT>:localhost:<MYPORT> <USERNAME>@hera-rsa.princeton.rdhpcs.noaa.gov`
3. To confirm the tunnel is working, in another Powershell: `ssh -m hmac-sha2-512-etm@openssh.com -p <MYPORT> <USERNAME>@localhost`
4. Now open VSCode, click the bottom left button to connect to a remote host, and in the SSH command, paste the above command from 3

# Mac/Linux
Dan's instructions are better than mine, see them here: https://github.com/danholdaway/dotfiles