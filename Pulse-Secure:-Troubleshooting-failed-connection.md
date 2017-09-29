# Notes from trying to troubleshooting failed connection / setup

Here are my notes of trying to connect to the UCSF VPN using the Pulse Secure client.  I will try to update this page with any new information I learn about this.  As of 2017-09-29 I still cannot connect to the UCSF VPN.


## Logs
Here is what the log looks like after attempting to connect using the Pulse Secure GUI; (i) open GUI, (ii) click 'UCSF' connection already added, (iii) enter credentials in separate windows, and eventually (iv) close the GUI.
```
20170929155203.968685 pulsesvc[p23006.t23006] pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded 
20170929155203.985124 pulsesvc[p23006.t23006] pulseui.info  proxy is direct://
20170929155203.985181 pulsesvc[p23006.t23006] pulseui.info Protocol :direct Credential :  (pulseProxy.cpp:58)
20170929155203.985193 pulsesvc[p23006.t23006] pulseui.info Proxy used is NULL (pulseUi.cpp:717)
20170929155203.985200 pulsesvc[p23006.t23006] pulseui.info Proxy Host is NULL (pulseUi.cpp:718)
20170929155203.985207 pulsesvc[p23006.t23006] pulseui.info Proxy Port is 0 (pulseUi.cpp:719)
20170929155203.985213 pulsesvc[p23006.t23006] pulseui.info Proxy UserName is NULL (pulseUi.cpp:720)
20170929155203.985219 pulsesvc[p23006.t23006] pulseui.info Proxy Password is NULL (pulseUi.cpp:721)
20170929155203.985226 pulsesvc[p23006.t23006] pulseui.error  Proxy is not used/set (pulseUi.cpp:751)
20170929155203.985234 pulsesvc[p23006.t23006] pulseui.info Proxy object is delete (pulseProxy.cpp:26)
20170929155206.578579 pulsesvc[p23006.t23006] pulseui.info Updating Preferred certificate:UCSF for connection  (pulseCertAuth.cpp:103)
20170929155206.599663 pulsesvc[p23006.t23006] pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded 
20170929155206.609881 pulsesvc[p23006.t23006] pulseui.info  proxy is direct://
20170929155206.610023 pulsesvc[p23006.t23006] pulseui.info Protocol :direct Credential :  (pulseProxy.cpp:58)
20170929155206.610059 pulsesvc[p23006.t23006] pulseui.info Proxy used is NULL (pulseUi.cpp:717)
20170929155206.610078 pulsesvc[p23006.t23006] pulseui.info Proxy Host is NULL (pulseUi.cpp:718)
20170929155206.610094 pulsesvc[p23006.t23006] pulseui.info Proxy Port is 0 (pulseUi.cpp:719)
20170929155206.610111 pulsesvc[p23006.t23006] pulseui.info Proxy UserName is NULL (pulseUi.cpp:720)
20170929155206.610144 pulsesvc[p23006.t23006] pulseui.info Proxy Password is NULL (pulseUi.cpp:721)
20170929155206.610161 pulsesvc[p23006.t23006] pulseui.error  Proxy is not used/set (pulseUi.cpp:751)
20170929155206.610176 pulsesvc[p23006.t23006] pulseui.info Proxy object is delete (pulseProxy.cpp:26)
20170929155206.619331 pulsesvc[p23006.t23006] pulseui.info About to start VPN connection: UCSF, baseUrl: https://remote.ucsf.edu/pulse (pulseUi.cpp:408)
20170929155213.65331 pulsesvc[p23006.t23006] pulseui.info Updating Preferred certificate:UCSF for connection  (pulseCertAuth.cpp:103)
20170929155213.65547 pulsesvc[p23006.t23006] pulseui.info In launchTunnel() (pulseUi.cpp:1054)
20170929155213.65665 pulsesvc[p23006.t23035] pulseui.info In startPulseService (pulseUi.cpp:1141)
20170929155213.93696 pulsesvc[p23006.t23035] pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
20170929155213.105453 pulsesvc[p23039.t23039] dsncuiapi.para DsNcUiApi::DsNcUiApi (dsncuiapi.cpp:75)
20170929155213.105535 pulsesvc[p23039.t23039] sysdeps.info restoring DNS settings... (sysdeps.cpp:975)
20170929155213.105550 pulsesvc[p23039.t23039] sysdeps.error rename /etc/jnpr-nc-resolv.conf => /etc/resolv.conf failed wirh error 2 (sysdeps.cpp:978)
20170929155213.105561 pulsesvc[p23039.t23039] sysdeps.error rename /etc/jnpr-nc-hosts.bak => /etc/hosts failed wirh error 2 (sysdeps.cpp:982)
20170929155213.105590 pulsesvc[p23039.t23039] IpcConn.error bind failed to port 4242. Error 98 (ncipc.cpp:85)
20170929155213.105605 pulsesvc[p23039.t23039] dsncuiapi.para DsNcUiApi::~DsNcUiApi (dsncuiapi.cpp:83)
20170929155213.112041 pulsesvc[p23006.t23035] pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
20170929155220.975847 pulsesvc[p23006.t23006] DSInet.info IVE host 169.230.251.90 resolved to 169.230.251.90, port 443 (dsinet.cpp:329)
20170929155220.976449 pulsesvc[p23006.t23006] dsssl.warn ssl_init : Failed to load CA certificates (DSSSLSock.cpp:1515)
20170929155221.46556 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.47385 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.49755 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.50451 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.104322 pulsesvc[p23006.t23006] pulseui.info Succesfully signed out from pulse (pulseUi.cpp:1100)
20170929155221.128150 pulsesvc[p23006.t23006] pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
20170929155221.128234 pulsesvc[p23006.t23006] pulseui.info pulsesvc is already terminated (pulseUi.cpp:193)
20170929155221.138606 pulsesvc[p23006.t23006] DSInet.info IVE host 169.230.251.90 resolved to 169.230.251.90, port 443 (dsinet.cpp:329)
20170929155221.138984 pulsesvc[p23006.t23006] dsssl.warn ssl_init : Failed to load CA certificates (DSSSLSock.cpp:1515)
20170929155221.221208 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.222340 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.225734 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.226739 pulsesvc[p23006.t23006] dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
20170929155221.286766 pulsesvc[p23006.t23006] pulseui.info Succesfully signed out from pulse (pulseUi.cpp:1118)
20170929155221.310327 pulsesvc[p23006.t23006] pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
20170929155221.310445 pulsesvc[p23006.t23006] pulseui.info pulsesvc is already terminated (pulseUi.cpp:193)
```

Here's the `diff` between logs of a successful connection (on a different machine) and the above failed attempt:
```diff
$ diff <(cut -d ' ' -f 3- pulsesvc.log.success) <(cut -d ' ' -f 3- pulsesvc.log.fail)
1,23c1,2
< pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded (pulseProxy.cpp:151)
< pulseui.info  proxy is direct:// (pulseProxy.cpp:185)
< pulseui.info Protocol :direct Credential :  (pulseProxy.cpp:58)
< pulseui.info Proxy used is NULL (pulseUi.cpp:717)
< pulseui.info Proxy Host is NULL (pulseUi.cpp:718)
< pulseui.info Proxy Port is 0 (pulseUi.cpp:719)
< pulseui.info Proxy UserName is NULL (pulseUi.cpp:720)
< pulseui.info Proxy Password is NULL (pulseUi.cpp:721)
< pulseui.error  Proxy is not used/set (pulseUi.cpp:751)
< pulseui.info Proxy object is delete (pulseProxy.cpp:26)
< pulseui.info In create new window (pulseUi.cpp:646)
< pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded (pulseProxy.cpp:151)
< pulseui.info  proxy is direct:// (pulseProxy.cpp:185)
< pulseui.info Protocol :direct Credential :  (pulseProxy.cpp:58)
< pulseui.info Proxy used is NULL (pulseUi.cpp:717)
< pulseui.info Proxy Host is NULL (pulseUi.cpp:718)
< pulseui.info Proxy Port is 0 (pulseUi.cpp:719)
< pulseui.info Proxy UserName is NULL (pulseUi.cpp:720)
< pulseui.info Proxy Password is NULL (pulseUi.cpp:721)
< pulseui.error  Proxy is not used/set (pulseUi.cpp:751)
< pulseui.info Proxy object is delete (pulseProxy.cpp:26)
< pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded (pulseProxy.cpp:151)
< pulseui.info  proxy is direct:// (pulseProxy.cpp:185)
---
> pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded 
> pulseui.info  proxy is direct://
33,34c12,13
< pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded (pulseProxy.cpp:151)
< pulseui.info  proxy is direct:// (pulseProxy.cpp:185)
---
> pulseui.info /usr/lib/i386-linux-gnu/libproxy.so.1 loaded 
> pulseui.info  proxy is direct://
48,50c27,43
< pulseui.info pid of pulsesvc = 2560 (pulseUi.cpp:145)
< pulseui.info received onConnect (pulseUiLib.cpp:444)
< DSInet.info IVE host remote.ucsf.edu resolved to 169.230.251.90, port 443 (dsinet.cpp:329)
---
> dsncuiapi.para DsNcUiApi::DsNcUiApi (dsncuiapi.cpp:75)
> sysdeps.info restoring DNS settings... (sysdeps.cpp:975)
> sysdeps.error rename /etc/jnpr-nc-resolv.conf => /etc/resolv.conf failed wirh error 2 (sysdeps.cpp:978)
> sysdeps.error rename /etc/jnpr-nc-hosts.bak => /etc/hosts failed wirh error 2 (sysdeps.cpp:982)
> IpcConn.error bind failed to port 4242. Error 98 (ncipc.cpp:85)
> dsncuiapi.para DsNcUiApi::~DsNcUiApi (dsncuiapi.cpp:83)
> pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
> DSInet.info IVE host 169.230.251.90 resolved to 169.230.251.90, port 443 (dsinet.cpp:329)
> dsssl.warn ssl_init : Failed to load CA certificates (DSSSLSock.cpp:1515)
> dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
> dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
> dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
> dsssl.info verify_server_cert_callback : Certificate verification - Successful (DSSSLSock.cpp:1577)
> pulseui.info Succesfully signed out from pulse (pulseUi.cpp:1100)
> pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
> pulseui.info pulsesvc is already terminated (pulseUi.cpp:193)
> DSInet.info IVE host 169.230.251.90 resolved to 169.230.251.90, port 443 (dsinet.cpp:329)
55a49,51
> pulseui.info Succesfully signed out from pulse (pulseUi.cpp:1118)
> pulseui.info pid of pulsesvc = 0 (pulseUi.cpp:145)
> pulseui.info pulsesvc is already terminated (pulseUi.cpp:193)
```