Question 1: What version of Apache is this company using?

Answer: The company is using Apache version 2.4.49.

Question 2: What CVE is associated with Apache 2.4.49 that allows path traversal?

Answer: The CVE that allows path travel to Apache 2.4.49 is CVE-2021-41773.

Question 3: What is the MITRE ATT&CK Technique ID?

Answer: The Technique ID is T1190.

Question 4: What ports are open and what services are running? Which service can be used to start a remote session on the target VM?

Answer: port 21, 22, 80, 139, and 445 are open. port 21: ftp (File Transfer Protocol), Port 22: ssh (Secure Shell), port 88: HTTP (Hyper Text Transfer Protocol), Port 139: netbios-ssn, and port 445: netbios-ssn. The service that can be used to remote access is SSH. This is becasue the company is using an older version of SSH, which can make your VM more vulnerable. 

Question 5: What is the username of the privileged account?

Answer: Sarah Johnson. sarah.johnson.technova.

Question 6: What is the decrypted password?

Answer: Think-Collect-Practical-Best-Gift

Question 7:  What did you find? Tell the instructor to move to the next stage.

Answer: The decrypted password belongs to Alex Rodriguez! Looks like Alex Rodriguez want to give himself admin control. 
<img width="605" height="517" alt="Screenshot 2026-01-31 191004" src="https://github.com/user-attachments/assets/97008ff7-c9dc-4ed6-a08b-1e47ee3ce76b" />

Reflection Questions and Answers.

1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?

From the beginning, I entered the url's for Technova index, LinkedIn, and GitHub. From there, I "carefully" read through the site pages (CTRL + F *wink* *wink*). Then, I enterted the commande, "nmap -sV -sC -p- 10.0.17.5" to see if this lousy tech company has any open ports. Spoiler alert, It does! And the one vulnerabel port is SSH (22)!!! I then eyed on two indivuduals, Sarah Johnson and Alex Rodruiguez. Sarah being the IT manager and ALex being the Security analyst. Why did I choose ALex? This is because if a Secuirty Analyst isn't careful, they can leave open ports on a network. Sadly enough, Alex did open port 22 which makes it easy for any adversary to access. Which makes me the adversary! I hacked into Alex's account using his password, "Think-Collect-Practical-Best-Gift." 

2. If you were TechNova's security team, at which stage do you think you could you have detected this attack? How?

I think running a scan before I clock out of work would make my systems more secure since this is where I would know which vulnerable port is open. I would also make my website HTTPS instead of HTTP because any packet that is sent on a HTTP website is easily readable on wireshark.

3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context.

I would rate the severity of Apache 2.4.49 a 8/10. This is because attackers do not need to use special tools. 
Attackers can do it over the internet, via ssh. 
Data theft, ls -la. 
In business context, the attack only works if the administrator changed the settings to be less secure. 

