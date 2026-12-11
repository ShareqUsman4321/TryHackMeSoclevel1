 Sender Policy Framework(SPF) allows internet service providers to tell whether a mail server is authorized to send mail for a certain domain or not.

SPF record: A DNS txt record containing a list of IP addresses that are allowed to send addresses on behalf of your domain

SPF workflow 
![](Images/Pasted%20image%2020261211183750.png)


Verification result:
Pass,Neutral,None: Accept
Softfail,permerror: allow but flag
Fail,Temperror: Reject

The SPF Surveyor tool from dmarcian enables us to gain a visual look at DNS records. It also helps ensure the record uses the correct syntax.

![](Images/Pasted%20image%2020261211183801.png)

DMARC: Domain based message authentication and reporting technical standard to protect users from spam or spoofing which uses a concept called alignment to tie the result of DKIM and SPF to the content of the mail through matching the domain in the return path to the one in the from path. If alignment fails then DMARC instructs server on how to handle the email per policy given


DKIM: An open standard for email authentication that is  used for DMARC alignment. It is better than SPF as it can survive forwarding
![](Images/Pasted%20image%2020261211183809.png)

Secure multi purpose internet mail extensions(S/MIME): standard protocol for sending digital signed and encrypted messages and consists of two components the digital signature and encryption

Next the room requires us to solve some ctfs using wire shark however since i dont know how to use wire shark i will first go and cover wirseshark 101 which THM itself recommends before attempting this ctf

Ok now that we are done with the wire shark room:
Again as always since i cannot post the answer myself and since i have already gone through the basics in the wire shark room itself i thought i would go through all of the things i learned in this room regarding wire shark that i did not learn here:

1/ You can use smtp.response.code to filter results based on response codes
2/ You can use smtp.rsp.parameter contains "insert whatever you want here" to filter smtp responses based on keywords
3/  imf standard for internal message format and is the standard structure used to format the actual contents of an email and lets   you inspect the contents of an email separately from the underlying SMTP server-to-server handshake which lets us search through email fields such as imf.subject, imf.from, imf.content.type.The imf l ayer contains the MIME boundaries where malicious attachments as well as headers like X-Mailer that reveal the exact software or script being used to generate that specific phishing campaign
4/ Under MIME there will be two encapsulated multipart part the first one is the plain text of the body and the second one is the binary section with the attachment file click it and go to content-transfer-encoding if you want the type of encoding used for the malicious attachment:
![](Images/Pasted%20image%2020261211215831.png)

Modern methods used to counter phishing:
1/ Email filtering based on IP and domain reputation

2/  Secure Email Gateways or SEGS that scan messages to detect spoofing attempts,impersonation attempts,etc

3/ Link Rewriting: Replaces suspicious or unknown URLs with safe, redirected ones, giving the system time to scan and verify the link.

4/ Sandboxing: isolating and testing malicious attachments in a safe and secure environment

