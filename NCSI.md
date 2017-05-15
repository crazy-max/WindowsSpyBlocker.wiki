# NCSI

Windows check a Microsoft site for connectivity, using the Network Connectivity Status Indicator site. NCSI performs a DNS lookup on `www.msftncsi.com` and sends a DNS lookup request for `dns.msftncsi.com`.

You can block this probe by adding the content of the `data/<type>/winX/extra.txt` hosts file and apply the alternative WindowsSpyBlocker NCSI by executing `WindowsSpyBlocker.exe` and select `NCSI > Apply WindowsSpyBlocker NCSI` :

![](img/ncsi/apply-20170515.png)

Then you can test your internet connection the Microsoft way :

![](img/ncsi/test-20170515.png)