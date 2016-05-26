<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### No Internet access on my network card ?

![](img/faq/no-internet-access-20160526.png)

Windows check a Microsoft site for connectivity, using the Network Connectivity Status Indicator site.

* NCSI performs a DNS lookup on `www.msftncsi.com`, then requests `http://www.msftncsi.com/ncsi.txt`. This file is a plain-text file and contains only the text Microsoft NCSI.
* NCSI sends a DNS lookup request for `dns.msftncsi.com`. This DNS address should resolve to `131.107.255.255`. If the address does not match, then it is assumed that the internet connection is not functioning correctly.

If you want to implement your own NCSI, [check this link](http://blog.superuser.com/2011/05/16/windows-7-network-awareness/).<br />
More info : https://technet.microsoft.com/en-us/library/cc766017%28WS.10%29.aspx
