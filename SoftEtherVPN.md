The SoftEtherVPN install is unattended with the exception of creating a user.
OS architecture will automatically be detected, and the appropriate files will be downloaded. 
You can choose between SecureNAT or Local Bridge*. We'll create one user and open the following ports:


- 1194
- 1701
- 1723
- 4500
- 500
- One custom port configured during install.

If you want to create/delete users or ports either run /opt/vpnserver/vpncmd or install the [SoftEther VPN Server Manager](http://www.softether-download.com/en.aspx?product=softether)

You can connect to your VPN server using the [Windows L2TP Client](https://www.softether.org/4-docs/2-howto/9.L2TPIPsec_Setup_Guide_for_SoftEther_VPN_Server/4.Windows_L2TP_Client_Setup) or the [SoftEther VPN Client](http://www.softether-download.com/en.aspx?product=softether) or any other device that supports L2TP.

Don't worry if you see the following during install.
<br />
`SIOCSIFADDR: No such device`<br />
`tap_soft: ERROR while getting interface flags: No such device`<br />
It's normal and will be corrected after the install is finished.

_Note:_ This will also work on a NAT VPS, just specify a custom port in your range.
You'll only be able to connect with the SoftEtherVPN client.

If you choose Local Bridge and TUN/TAP is disbled, SecureNAT will be used instead.

_Special thanks to:_
_jhenkens & Lincoln Lee_