####To avoid problems finding and downloading newsgroups, port 119 needs to be accessible. If this port is not accessible you'll see the follow error message: 

Connection Refused Error on Windows                           |  Connection Refused Error on Unix
:------------------------------------------------------------:|:--------------------------------------------------------:
![](https://raw.githubusercontent.com/leonarduk/unison/master/images/error_win.png)  |  ![](https://raw.githubusercontent.com/leonarduk/unison/master/images/error_unix.png)

####To fix this issue, you need to open port 119 and allow connection
<table>
  <tr>
    <th colspan=2>Open port on Windows </th>
 	
  </tr>
  <tr>
    <td><br>1. Go to Control Panel. Click the System and Security link and
then click Windows Firewall.You see the main Windows Firewall 
control window.<br><br></td>
    <td>screenshot</td>		
  </tr>
  <tr>
    <td><br>2. On the left, click the Advanced Settings link.
You see the Windows Firewall sanctum sanctorum<br><br></td>
    <td>screenshot</td>		
  </tr>
 <tr>
    <td><br>3. On the left, click Inbound Rules. Then, on the right, under Actions, click the New Rule link.
Windows Firewall shows you the New Inbound Rule Wizard.<br><br></td>
    <td>screenshot</td>		
  </tr>
 <tr>
    <td><br>4. Select the option marked Port and click Next.
The wizard asks you to specify which ports<br><br></td>
    <td>screenshot</td>		
  </tr>
 <tr>
    <td><br>5. In the Specific Local Ports box, type 119 and then click Next.<br><br></td>
    <td>screenshot</td>		
  </tr>
 <tr>
    <td><br>6. Choose Allow the Connection and click Next.
The New Inbound Rule Wizard wants to know whether it should apply this rule if you’re connected to a domain network, a private network, or a public network. The safest option is to make it only open on your home network.<br><br></td>
    <td>screenshot</td>		
  </tr>
 <tr>
    <td><br>7. Check the boxes for Private or any other desired network type, and then click Next.
The wizard asks that you give the rule a name and, optionally, a description.<br><br></td>
    <td>screenshot</td>		
  </tr>
 <tr>
    <td><br>8. Type a name (usually the name of whatever program required the opening). Click Finish.
Your new rule appears in the Inbound Rules list. It takes effect immediately.<br><br></td>
    <td>screenshot</td>		
  </tr>
</table>

####Open port on Unix
```
sudo iptables -A INPUT -p tcp --dport 119 -j ACCEPT
sudo iptables -A OUTPUT-p tcp --dport 119 -j ACCEPT
```

####If the issue still remains you can either configure your router to port forward port 119 Or change your internet connection. 