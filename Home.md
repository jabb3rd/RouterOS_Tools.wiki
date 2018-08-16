Welcome to the RouterOS_Tools wiki!

Here are some tools for RouterOS security testing purposes. Please use them only in your own networks, or with the permission of the owner.

# Credentials' extractor

winbox-extract-passwords.py is based on [winbox service vulnerability](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-14847)
It's based on [PoC](https://github.com/jabberd/RouterOS_Tools/blob/master/poc/getuserdat.py), which is, initially, has come from [this script](https://github.com/jabberd/RouterOS_Tools/blob/master/poc/getfile.py) and from [there](https://github.com/BigNerd95/RouterOS-Backup-Tools/blob/master/extract_user.py) (thanks to [BigNerd95](https://github.com/BigNerd95/))
The tool aims to quickly get the credentials from the hosts' list, which is a plain text file with one host per line. The tools doesn't scan hosts itself, so you have to use nmap or anything like that. Also there's an issue: sometimes the credentials aren't downloaded with the first run (it makes only one attempt per host), so you probably have to handle it by yourself.

# Credentials' bruteforcers