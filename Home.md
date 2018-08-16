Welcome to the RouterOS_Tools wiki!

Here are some tools for RouterOS security testing purposes. Please use them only in your own networks, or with the permission of the owner.

# Credentials' extractor
[winbox-extract-passwords.py](https://github.com/jabberd/RouterOS_Tools/blob/master/winbox-extract-passwords.py) is based on [winbox service vulnerability](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-14847).
It's based on [PoC](https://github.com/jabberd/RouterOS_Tools/blob/master/poc/getuserdat.py), which is, initially, has come from [this script](https://github.com/jabberd/RouterOS_Tools/blob/master/poc/getfile.py) and from [there](https://github.com/BigNerd95/RouterOS-Backup-Tools/blob/master/extract_user.py) (thanks to [BigNerd95](https://github.com/BigNerd95/))
The tool aims to quickly get the credentials from the hosts' list, which is a plain text file with one host per line. The tools doesn't scan hosts itself, so you have to use nmap or anything like that. Also there's an issue: sometimes the credentials aren't downloaded with the first run (it makes only one attempt per host), so you probably have to handle it by yourself.

# Credentials' bruteforcers
All these tools use predefined hosts' list (or a single host name) and login/password list (or just _--default_ parameter to use "admin" with an empty password). The hosts' list is described above, and the login/passwords list is also a plain text file, in which logins and passwords are delimited by **Tab**, a pair per line.

## Bandwidth-test service (enabled by default at port 2000/tcp)
If the service is configured to authenticate a session (by default), it can be used to check a login/password combination validity. If the service allows anonymous connections, then it's not available to validate the credentials. Please pay attention when securing your networks to disable, if not needed, or properly filter out the access to the bandwidth-test service (using /ip firewall filter).

## Winbox service (enabled by default at port 8291/tcp)
There is the [standalone](https://github.com/jabberd/RouterOS_Tools/blob/master/winbox-brute.py) version, in which a winbox protocol is partially implemented. It's rough and can be rather incorrect, but in most cases the tool helps to check the credentials' validity. The [second](https://github.com/jabberd/RouterOS_Tools/blob/master/winbox-brute-exe.py) version does not implement the protocol itself, it just uses the official [winbox.exe](https://mikrotik.com/download/winbox.exe) program. You could have an old winbox.exe version to try to check the creds at some old RouterOS devices in the case the standalone version doesn't handle them. You have to put winbox.exe somewhere and edit the corresponding paths in the source. I tested this version in Linux with Wine installed, so there's no guarantee that it works anywhere else. I strongly recommend to use Xvfb and set up DESKTOP environment variable to launch this version to avoid the popping up Winbox windows everywhere on the screen. But even with Xvfb, this version is much more slower than the first one.
