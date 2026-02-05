Deliverable 1: Enter and see if you get their page.

<img width="1000" height="1000" alt="Screenshot 2026-02-02 133549" src="https://github.com/user-attachments/assets/74cd83f5-8d58-49fa-a3f9-598536a5f5e9" />

Deliverable 2:

<img width="1273" height="922" alt="Screenshot 2026-02-02 133746" src="https://github.com/user-attachments/assets/88a7a153-be25-4002-a8a4-9024fd7b873b" />

Deliverable 3:

Take a snip of the result when Neighbor 1 edits (or attempts to edit) the file.

When neighbor 1 attempts to edit the file, it makes it so you have to make a new txt file.

<img width="1268" height="920" alt="Screenshot 2026-02-02 140338" src="https://github.com/user-attachments/assets/8fb9df8f-617b-43cb-8953-3e819d6da46f" />


Take a snip of the result when Neighbor 2 edits (or attempts to edit) the file. 

With neighbor 2, it has read and write privileges. So the file was able to be edited.

<img width="1280" height="915" alt="Screenshot 2026-02-02 140621" src="https://github.com/user-attachments/assets/802a7071-ec90-48a5-bed0-3b1c48aaef9f" />


Why is it important to have multiple layers of security instead of relying on just one? Give a specific example from the lab.

Multiple layers of security are needed because they ensure authentication and authorization. A good example of this is Remote Desktop. When one neighbor attempts to connect to the PC, the host has to accept the request in order for the neighbor to take control of the host's computer.

When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.

Let's use the Web Store scenario!

I am hosting an online store on a web server. I want customers from all over the world to view my super luxurious products and make purchases, but I do not want them to access my server's internal files. To accomplish that, I configure the firewall to allow traffic on port 443 (HTTPS). This makes it so customers can browse the site securely. One last port I would 100% disable is port 22 (SSH)! 

Imagine you accidentally gave a user “Full Control” permissions instead of “Read Only” on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?

Oh, numerous things can go haywire. One of the crucial ways a user can change that file is the financial data. They can leak that data or potentially lie about the statistics, making the company go bankrupt.

You created user accounts with “simple passwords for sharing purposes” in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?

This would be a terrible idea because they contain very short and simple passwords. Another factor is if a hacker were to somehow hack into Champlain College's servers, they could quite literally use password-cracking software, and they could get in. What I would do instead is force a 12-character, uppercase, lowercase, and random character password.

Think about a website or online service you use regularly. Identify at least TWO types of access control that the service probably uses to protect your data. Be specific.

I access my bank account a lot! A banking app uses MFA, or multi-factor authentication. While yes, a hacker might be able to obtain my password, they will need my physical phone or biometric data.

If I were to report an incident in my transactions, the bank would use RBAC. The bank assigns specific roles to its staff. A customer support agent has the support role, which allows them to see my recent transaction history to help with a dispute, but not the ability to transfer money out of my account. 