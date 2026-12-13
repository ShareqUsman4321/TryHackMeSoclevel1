In this room we act as a soc and we have been asked to analyze a suspicious email sent over to us by a sales executive in the company.

![](Images/Pasted%20image%2020261212102252.png)
The first parts of the CTF were very easy as they simply required information from different email headers. After which we began analyzing the source message and extracting information such the Ip address of the sender


![](Image/Pasted%20image%2020261212103444.png)
We then used whois from the command terminal to find who owned the domain
![](Images/Pasted%20image%2020261212111100.png)
We then ran an spf record check on the return-path domain
![](Images/Pasted%20image%2020261212111310.png)
We also performed a DMARC look up to access the DMARC record of this domain
![](Images/Pasted%20image%2020261213153815.png)We then downloaded the attachment on the email and converted it into a has using sha256sum and then looked up the required information such as file size and type from virus total
