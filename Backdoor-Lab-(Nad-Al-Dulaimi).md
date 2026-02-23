Deliverable 1:
<img width="2119" height="944" alt="Screenshot 2026-02-16 132853" src="https://github.com/user-attachments/assets/7043efa9-3bf3-4e0a-a24d-2faf94aed4db" />

Deliverable 2: Bob is Aiden.

<img width="1516" height="950" alt="Screenshot 2026-02-16 135955" src="https://github.com/user-attachments/assets/dfa25593-f25b-4775-b918-6a6603e9d318" />

Deliverable 3: 

<img width="1722" height="897" alt="Screenshot 2026-02-19 131440" src="https://github.com/user-attachments/assets/29b974bc-117c-4168-bb86-5944ff304f0c" />

Deliverable 4: There is no output since Aiden is connected to my Kali machine.

<img width="1143" height="861" alt="Screenshot 2026-02-19 131641" src="https://github.com/user-attachments/assets/b1c00e49-cebe-4753-9452-c78928a29b62" />

Deliverable 5: I am Bob!!

<img width="530" height="327" alt="image" src="https://github.com/user-attachments/assets/8a25e6da-5bb8-4c64-8fd8-3aa99ddab611" />

Deliverable 6: 

<img width="873" height="869" alt="Screenshot 2026-02-19 132744" src="https://github.com/user-attachments/assets/00f1eddf-5b28-4c35-9465-613746f0fc13" />

Deliverable 7: I am EVE! Hacked into Aiden's computer.

<img width="814" height="869" alt="Screenshot 2026-02-19 132908" src="https://github.com/user-attachments/assets/53d48e1f-8694-4537-8a92-11b2c2cd7846" />

Deliverable 8:

<img width="854" height="873" alt="image" src="https://github.com/user-attachments/assets/c6289c94-6dba-4f3c-904e-534dd87187ab" />

Deliverable 9:

<img width="860" height="878" alt="Screenshot 2026-02-19 133132" src="https://github.com/user-attachments/assets/42e99e2a-6d4c-496e-9427-f7342a25557c" />

Deliverable 10:

<img width="1333" height="2000" alt="Untitled design" src="https://github.com/user-attachments/assets/1f6093e9-734b-4349-bff5-2af23ecc8c8c" />

Deliverable 11: Reflection Questions

Explain, in your own words, how the nc -lvp 8001 listener and nc X.X.X.X 8001 client produced an interactive shell. Which side is executing the shell process in each variant?


The interactive shell was produced by redirecting a shell's standard input and output through a network socket created by the Netcat (nc). If I were to target a host, it would be (nc -lvp 8001 -e /bin/bash). For a command client, (nc [the target's IP] 8001. 

What is the difference in behavior between nc -lvp 8001 and nc -lvp 8001 -e /bin/bash? Why does the -e option change the attacker's capabilities?

In simple context, the "nc -lvp 8001" is essentially the listener, which just displays text. The "nc -lvp 8001 -e /bin/bash" is the backdoor, which means I am able to execute any command I desire. This is a No Bueno!!!

Why does sending plain text (e.g., echo “password is 1337” > FakeEvidenceHere.txt) demonstrate persistence of command execution, and where is that file stored?

Running the(echo "password" > file.txt) proves persistence because it changes the target's hard drive. The file itself will be stored on the target's machine.

How might an attacker escalate from this simple shell to long-term control? List at least three techniques (e.g., persistence mechanisms, privilege escalation, scheduling tasks).

* Persistance

* Privalge Escalation, getting root

* Adding a new user or SSH key. This means the attacker no longer needs to run netcat.

Examine the ausearch output from your bash-from-nc rule. What specific information does the audit log capture about the bash execution? Identify at least 4 key fields (e.g., timestamp, user, process ID, parent process) and explain why each would be valuable to a security analyst.

* Timestamp (msg=audit): This is the "when." It records the exact date and time the shell was opened, allowing securirty analysts to create a timeline of the attack.

* Process Title (proctitle): This is the "what." It shows the full command (nc -lvp 8001 -e /bin/bash), proving a backdoor was intentionally created.

* Event ID (19259, or any number): This is the "link." This unique nuber connects this specific log to other related activities, like file edits or network gaps, across the entire system.

* User ID (auid/uid): This is the "who." It identifies which user account was used to run the command, helps determine if the attacker has reached a "root" status. 

Your audit rule captured the bash execution on port 8001. If an attacker used port 443 instead (HTTPS), would your current rules still detect the activity? Why or why not? How might you modify your audit rules to be more flexible?

No, my current rules would not detect the activity. This is because the command "grep 8001" is specifaclly looking for the number "8001." Port 443 is used for standard web traffic, which makes it blend in with normal activity and bypasses rules looking for port 8001. 

If I were to make my rules more flexible (I'm not):

* I would create a rule that triggers whenever "/bin/bash" is launched by "nc."
* I would also track all network activity (boring) from untrusted user IDs rather than a specifc port numbers.
