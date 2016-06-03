# Capture with Wireshark

## About

**Wireshark** is the well known network protocol analyzer.

* https://www.wireshark.org/

## Capture

To capture / log traffic with this application, you will have to select the correct adapter and enter a filter :

![](img/tools/wireshark/wireshark-welcome-20160529.png)
> Filter: `not arp and port not 53 and not icmp and not icmp6 and not broadcast`<br />
> Adapter: Ethernet

The click on your adapter to start the capture.

Or you can use a batch script :

```
@ECHO OFF

"C:\Program Files\Wireshark\dumpcap.exe" -i 1 -f "not arp and port not 53 and not icmp and not icmp6 and not broadcast" -w "C:\tmp\cap.pcapng"
```
> Where `-i 1` is the number of your adapter (here Ethernet)

## Parse

To parse the capture, you can use the Statistics menu.

### IPv4 Endpoints

![](img/tools/wireshark/wireshark-stats-endpoints-20160529.png)
> Go to Statistics > Endpoints, then select IPv4 tab<br />
> Copy CSV

### HTTP Requests

![](img/tools/wireshark/wireshark-stats-http-requests-20160529.png)
> Go to Statistics > HTTP > Requests<br />
> Save as CSV
