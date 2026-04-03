<h1>SOC169 - Possible IDOR Attack Detected</h1>


<h2>Description</h2>
This lab reviews a possible IDOR attack alert triggered by SOC169. According to the security alert, the HTTP POST request contains /get_user_info/ in its parameters. Thats a red flag. Users sending parameters isn't inherently malicious, but the server should validate authorization of the user before returning the requested data. The alert reason was consecutive requests were being made to the same page. By itself that wouldnt be an issue, but in this context it could be a enumeration attempt from the attacker sending succesive and predictive requests in order to obtain unauhorized data that belongs to another user. Let’s analyze the alert and take a closer look at the potential impact.
<br />


<h2> Utilities Used</h2>

- <b>LetsDefend SIEM</b> 
- <b>LetsDefend Email Security</b>
- <b>LetsDefend EDR</b>
- <b>VirusTotal</b>

<h2>Environments Used </h2>

- <b>Windows 10</b> (22H2)

<h2>Alert walk-through:</h2>

<p align="center">
Go to investigation channel in Monitoring to get the context of the alert: <br/>
<img src="https://i.imgur.com/0WmgrZT.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
After taking ownership of the case, the rule name was triggered by a combination of /get_user_info/ and these repeated request being made from an external user. This is  HTTPS POST inbound traffic being sent from an external IP into an Internal server. :  <br/>
<img src="https://i.imgur.com/CVMCejd.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/RJif02I.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/JVou1sW.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
DIGITALOCEAN is the owner. This is inbound traffic. Based off of VT details and relations it appears to a static IP assigned by this cloud vps provider to the endpoint. IP address is listed has a -1 community score. Traffic is not coming from company network, its external. Hostname: WebServer1005. The owner is webadmin35. Last login was on Feb, 15, 2022, 01:43 PM <br/>
<img src="https://i.imgur.com/vteJtIy.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/GCrLuDJ.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/GrXfdz2.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />
<br />
Now examine the URL parameters for any suspcious behavior embedded in the Request:  <br/>
<img src="https://i.imgur.com/RjCFTPV.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
When analyzing the raw logs in LM, you'll see successive and predictive patterns of user-controlled input being deployed to the server in each request. This is a typical IDOR attack pattern.  <br/>
<img src="https://i.imgur.com/4CxZqee.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/vQNgjEi.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/dt5ahi3.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/uATGfwe.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />
<br />
The traffic was malicious because it contained the IDOR payload attack patterns:  <br/>
<img src="https://i.imgur.com/sCujGob.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was IDOR:  <br/>
<img src="https://i.imgur.com/u1dOxvU.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Email Security was checked to determine whether this alert was triggered by a scheduled pen test or a security simulation. After searching the inbox by the hostname, IP address, and username, no emails were found validating this activity as planned work:  <br/>
<img src="https://i.imgur.com/TowIxaS.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/JE0TVr8.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was an inbound HTTP request. Internet to Company Network:  <br/>
<img src="https://i.imgur.com/h3wEizW.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
check if the attack was successful:  <br/>
<img src="https://i.imgur.com/toHZfZt.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
Although IDOR payloads requests were allowed by the device, after analysing the web server’s network actions and browser history in End Point Security, post delivery exploitation was unsuccessful. The server didnt execute or respond to any of the requests being made by the attacker : <br/>
<img src="https://i.imgur.com/uyiBWA0.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/AUxUyaV.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
Attack was unsuccessful. :  <br/>
<img src="https://i.imgur.com/ClHmwIZ.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Add the artifacts that were examined in the investigation :  <br/>
<img src="https://i.imgur.com/aBmfKeo.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was an unsuccesful attack, so escalation is not needed :  <br/>
<img src="https://i.imgur.com/wjPCpa8.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
write your analyst notes from the case. click confirm and youre finished! Next closing the case..:  <br/>
<img src="https://i.imgur.com/xLCbQke.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Lastly, the alert triggered was a True Positive because the security system correctly identified IDOR payloads being delivered to the web server :  <br/>
<img src="https://i.imgur.com/G8Ekp7f.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
