For this room we were given the freedom in which tool we would use amongst which was SPLUNK which is the option i am most familiar with so I decided to use it:
![](Imaeges/Pasted%20image%2020261219165314.png)

First we will head over to the alert queue which as you can see in the above screen shot if flashing with a red dot:
![](Images/Pasted%20image%2020261219181550.png)
Here we see we have a inbound email marked high for severity which we will take ownership off before we write an incident report. We will report this one in as a true positive and list the URL as indicators of attack and state there is no reason for further escalation since the firewall successfully prevented the user from accessing the blocked website. 

The remaining alerts are all of equal severity so we will start by taking ownership of the most oldest ones:
![](Images/Pasted%20image%2020261219182145.png)The analysis of the associated link came back clean:
![](Images/Pasted%20image%2020261219182339.png)
Lets use the SIEM tool to look for the logs:
![](Images/Pasted%20image%2020261219183224.png)There seems to be no malicious activity ongoing here and we know from the companies employment documentation that these are all real employees:
![](Images/Pasted%20image%2020261219183527.png)So this seems to be a false positive:
![](Images/Pasted%20image%2020261219183934.png)Onto the next alert:
![](Images/Pasted%20image%2020261219184018.png)Just from analyzing the subject line alone this seems like a phishing email and the added sense of urgency at the end adds to those suspicions. Let's perform a WHOIS lookup to see if Amazon owns the amazon.biz domain or not because if they don't then we will mark this alert a true positive and on that note we should also analyze the URL itself for more evidence:
![](Images/Pasted%20image%2020261219184528.png)![](Pasted%20image%2020261219184654.png)The domain is owned by Amazon however attackers can still forge a from address and we can't confirm that until we have looked at the SPF,DMARC and DKM checks however those are not included in the alert logs so we will have to treat this assumption as the truth for now. So we have submitted it as a true positive

Onto the next one:
![](Images/Pasted%20image%2020261219211244.png)Lets start by checking if the domain is registered by microsoft:
![](Images/Pasted%20image%2020261219211727.png)It seems its currently unregistered lets check the URL:
![](Images/Pasted%20image%2020261219212000.png)The URL has been marked as suspicious that combined with the domain being unregistered and combined with the content of the subject line is why we will mark this as a True positive
