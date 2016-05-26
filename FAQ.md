<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [No Internet access on my network card](#no-internet-access-on-my-network-card)
- [Couldn't connect to the update service](#couldnt-connect-to-the-update-service)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### No Internet access on my network card

![](img/faq/no-internet-access-20160526.png)

Windows check a Microsoft site for connectivity, using the Network Connectivity Status Indicator site.

* NCSI performs a DNS lookup on `www.msftncsi.com`, then requests `http://www.msftncsi.com/ncsi.txt`. This file is a plain-text file and contains only the text Microsoft NCSI.
* NCSI sends a DNS lookup request for `dns.msftncsi.com`. This DNS address should resolve to `131.107.255.255`. If the address does not match, then it is assumed that the internet connection is not functioning correctly.

If you want to implement your own NCSI, [check this link](http://blog.superuser.com/2011/05/16/windows-7-network-awareness/).<br />
More info : https://technet.microsoft.com/en-us/library/cc766017%28WS.10%29.aspx

### Couldn't connect to the update service

![](img/faq/could-not-connect-update-service-20160526.png)
> We couldn't connect to the update service. We'll try again later, or you can check now. If it still doesn't work, make sure you're connected to the Internet.

If you've got this message when you want to process a Windows Update, there's maybe a problem with some hosts and/or firewall rules that need to be updated :
* First remove all WindowsSpyBlocker firewall rules (with .bat script) and check again. If it works [post an issue](https://github.com/crazy-max/WindowsSpyBlocker/issues/new).
* Otherwise remove WindowsSpyBlocker hosts and check again. If it works [post an issue](https://github.com/crazy-max/WindowsSpyBlocker/issues/new).
* Otherwise there is a problem with your ISP !
