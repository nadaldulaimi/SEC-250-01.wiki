Question 1: What version of Apache is this company using?

Answer: The company is using Apache version 2.4.49.

Question 2: What CVE is associated with Apache 2.4.49 that allows path traversal?

Answer: The CVE that allows path travel to Apache 2.4.49 is CVE-2021-41773.

Question 3: What is the MITRE ATT&CK Technique ID?

Answer: The technique ID is T1190.

Question 4: What ports are open, and what services are running? Which service can be used to start a remote session on the target VM?

Answer: Ports 21, 22, 80, 139, and 445 are open. Port 21: FTP (File Transfer Protocol), port 22: SSH (Secure Shell), port 88: HTTP (Hyper Text Transfer Protocol), port 139: NetBIOS-SSN, and port 445: NetBIOS-SSN. The service that can be used for remote access is SSH. This is because the company is using an older version of SSH, which can make your VM more vulnerable. 

Question 5: What is the username of the privileged account?

Answer: Sarah Johnson. sarah.johnson.technova.

Question 6: What is the decrypted password?

Answer: Think-Collect-Practical-Best-Gift

Question 7: What did you find? Tell the instructor to move to the next stage.

Answer: The decrypted password belongs to Alex Rodriguez! It looks like Alex Rodriguez wants to give himself admin control. 

<img width="605" height="517" alt="Screenshot 2026-01-31 191004" src="https://github.com/user-attachments/assets/97008ff7-c9dc-4ed6-a08b-1e47ee3ce76b" />

Reflection Questions and Answers.

1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?

From the beginning, I entered the URLs for Technova Index, LinkedIn, and GitHub. From there, I “carefully” read through the site pages (CTRL + F *wink* *wink*). Then, I entered the command “nmap -sV -sC -p- 10.0.17.5” to see if this lousy tech company has any open ports. Spoiler alert: it does! And the one vulnerable port is SSH (22)!!! I then eyed two individuals, Sarah Johnson and Alex Rodriguez. Sarah being the IT manager and Alex being the security analyst. Why did I choose Alex? This is because if a security analyst isn't careful, they can leave open ports on a network. Sadly enough, Alex did open port 22, which makes it easy for any adversary to access. Which makes me the adversary! I hacked into Alex's account using his password, “Think-Collect-Practical-Best-Gift.” 

2. If you were TechNova's security team, at which stage do you think you could have detected this attack? How?

I think running a scan before I clock out of work would make my systems more secure since this is where I would know which vulnerable port is open. I would also make my website HTTPS instead of HTTP because any packet that is sent on an HTTP website is easily readable on wireshark.

3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context.

I would rate the severity of Apache 2.4.49 an 8/10. This is because attackers do not need to use special tools. 
Attackers can do it over the internet via ssh. 
Data theft, ls -la. 
In a business context, the attack only works if the administrator changed the settings to be less secure. 

4. After reading the risk acceptance form, explain WHY TechNova chose to keep the vulnerable server running instead of patching it immediately.

Technova decided to keep the vulnerable server running due to money. Technova is being paid $2.4 million annually by a big client named MegaCorp. Technova is afraid that once compatibility diminishes, if they upgraded, it would result in cutting ties with MegaCorp.

5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs.

I think Technova's decision to keep the old servers running is flawed. This is because new exploits will be developed and would cost the company millions or even billions if they were to keep the same server running for years on end.

6. What compensating controls (safety measures) did TechNova put in place to reduce risk while keeping the vulnerable server running?

Technova used 3 safety measure.

1. Isolation: They placed the server in a separate, as TechNova calls it, “test subnet,” meaning it was not connected to the main network.
2. Access Control: They restricted this server to be “internal only,” meaning it was not supposed to be exposed to the public internet.
3. Monitoring: The security team was assigned to review the server's logs on a “weekly” basis to check for signs of an attack.

<img width="571" height="711" alt="NEW IMAGE" src="https://github.com/user-attachments/assets/cd0872f9-fdb3-469d-811d-8aa909f7309c" />


7. Are these compensating controls adequate? What additional controls would you recommend?

Adequate? That's a generous word to say to the TechNova Security Analyst. Here is what I would recommend to secure TechNova security.

Real-Time Monitoring should be crucial. Instead of a weekly diagnosis, TechNova should implement IDS, or Intrusion Detection System, daily to monitor network or system hardware. 

8. Is it ethical for a company to knowingly run vulnerable systems? 

It is not ethical for a company to run a vulnerable system because it will cost the company financially and put the employees sensitive information at risk.

9. Under what circumstances is this acceptable vs. negligent?

I do not think what TechNova did is acceptable, which means they are putting themselves and the employees at risk. TechNova was negligent because of their weak defenses, false security, and, most greedy of them all, profit over safety. 

10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not?

The leadership team should definitely face legal consequences. This is because the leadership team knew of the vulnerabilities on their server, but they chose profit over safety.

