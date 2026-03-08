Challenge 1: File Upload XSS

Step 1: 
<img width="323" height="172" alt="Screenshot 2026-02-09 131345" src="https://github.com/user-attachments/assets/4e6ac556-cdc1-466f-a2fb-9eac6ce5f510" />

Step 2:
<img width="1182" height="362" alt="Screenshot 2026-02-09 131606" src="https://github.com/user-attachments/assets/48321c55-3371-4808-88b4-03681bf76d40" />

Step 3:

<img width="612" height="241" alt="Screenshot 2026-02-09 131637" src="https://github.com/user-attachments/assets/5982aeb7-33d6-4a30-874a-a890dd4c03d8" />

This vulnerability would fall into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert.

Scirpts can be executed when the alert is viewed, which can be catastrophic. 

If I were to fix this vulnerability, I would treat all user input as "untrusted."

Challenge 2: Stored XSS


Step 1:
<img width="218" height="30" alt="image" src="https://github.com/user-attachments/assets/4a34a7ea-82e8-4a78-83a6-f992ad97472a" />

Step 2: 
<img width="1183" height="465" alt="Screenshot 2026-02-12 131645" src="https://github.com/user-attachments/assets/8c61c4be-ea09-49de-bd5f-8b8d24f1609c" />

Step 3: 
<img width="1231" height="473" alt="Screenshot 2026-02-12 131529" src="https://github.com/user-attachments/assets/f8d3f861-0d2d-466a-be0a-50d3371fed8d" />

This vulnerabilty would fall into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert as a normal user.

Same as above, Scirpts can be executed when the alert is viewed, which can be catastrophic.

To fix this, I would properly clean all snippets and make sure all attributes are properly retained. 

Challenge 3: Reflected XSS attack

Step 1: 
<img width="1180" height="366" alt="Screenshot 2026-03-08 165339" src="https://github.com/user-attachments/assets/a2dfd287-580e-4b7a-81c0-9028c97960a5" />


Step 2: 
<img width="1184" height="116" alt="Screenshot 2026-03-08 165344" src="https://github.com/user-attachments/assets/7f1c9014-5f2f-43e2-bf5b-0e7b8d5d8fff" />


I unfortunately could not get this challange to work.

Challenge 4: Stored XSS via HTML Attribute

Step 1: 
<img width="370" height="30" alt="Screenshot 2026-02-12 133346" src="https://github.com/user-attachments/assets/c4595022-e309-428d-aab5-2d5a79b54e84" />

Step 2: 
<img width="1251" height="877" alt="Screenshot 2026-02-12 134158" src="https://github.com/user-attachments/assets/4c03078b-26c9-40b8-9148-9c8a3357a9f8" />

Step 3: 
<img width="1259" height="682" alt="Screenshot 2026-02-12 134316" src="https://github.com/user-attachments/assets/6fa01df0-22d1-41d5-95f8-01aa44070288" />

This vulnerabilty would fall into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert as a normal user.

Same as above, Scirpts can be executed when the alert is viewed, which can be catastrophic.

To fix this, I would properly clean all snippets and make sure all attributes are properly retained along with using a proper text scraper.

Challenge 5: Stored XSS via AJAX

Step 1: 
<img width="262" height="61" alt="Screenshot 2026-02-15 202139" src="https://github.com/user-attachments/assets/404ea199-2904-44d5-8ff0-d713c0c9cb90" />

Step 2:
<img width="1013" height="470" alt="Screenshot 2026-02-15 202228" src="https://github.com/user-attachments/assets/ace3402f-6426-4eec-ac09-2e880ae3cb31" />

Step 3: 
<img width="1278" height="471" alt="Screenshot 2026-02-15 202308" src="https://github.com/user-attachments/assets/e320b846-48e3-4d2c-b299-6d504ade415c" />

This vulnerabilty would fall into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert as a normal user.

Same as above, Scirpts can be executed when the alert is viewed, which can be catastrophic.

To fix this, I would properly clean all snippets and make sure all attributes are properly retained along with using a proper text scraper and a JSON parser.

Challenge 6: Elevation of Privilege

Step 1: 
<img width="623" height="373" alt="Screenshot 2026-03-08 161339" src="https://github.com/user-attachments/assets/b40dd745-327c-49f5-89c9-293993de0c34" />


Step 2: 
<img width="1181" height="52" alt="Screenshot 2026-03-08 161535" src="https://github.com/user-attachments/assets/dca543b3-15a2-4b4d-b0c4-bc94248c2dc2" />

I would argue that the vulnerability I found would fit into the "Broken Access Control" because of the client side trust and privilege escalation.

When a simple user gains access to administrator privileges this could be catastrophic, as they can do almost whatever they want with user data and the site itself.

To fix this vulnerability, I would have server side validation to authorize requests.

Challenge 7: Cookie Manipulation

Step 1: 
<img width="1180" height="323" alt="Screenshot 2026-03-08 162007" src="https://github.com/user-attachments/assets/7b4f5539-9add-4b98-a327-4d6686128ed6" />

Step 2: 
<img width="1181" height="962" alt="Screenshot 2026-03-08 162033" src="https://github.com/user-attachments/assets/bf7ab798-09ad-4b91-b684-04412f9e1627" />

I would argue that the vulnerability I found would fit into the "Authorization and Identification Failure" because of the weak session management and the ability to hijack sessions.

When a simple user gains access to administrator privileges this could be catastrophic, as they can do almost whatever they want with user data and the site itself.

To fix this vulnerability, I would make session ids random and not easily guessed; store session ids server side; and add cookie security flags.

Challenge 8: Cross-Site Request Forgery (XSRF)

Step 1: 
<img width="781" height="32" alt="image" src="https://github.com/user-attachments/assets/0f1d50ae-a5b5-488c-9f64-7e4986d89856" />

Step 2: 
<img width="1181" height="448" alt="image" src="https://github.com/user-attachments/assets/992f585e-8b15-4e55-81d2-324361ad1ee2" />

Step 3: 
<img width="1183" height="277" alt="Screenshot 2026-03-08 163057" src="https://github.com/user-attachments/assets/c821fe81-ca1f-4e59-8c11-409c863aa3be" />

Challenge 9: Cross Site Script Inclusion (XSSI)

Step 1: 
<img width="1024" height="168" alt="Screenshot 2026-03-08 163405" src="https://github.com/user-attachments/assets/c5c19b16-b12c-4ffb-9b49-24d726fa0297" />

Step 2: 
<img width="1178" height="248" alt="Screenshot 2026-03-08 163742" src="https://github.com/user-attachments/assets/590038f6-d69d-4410-a8d9-5c9a3e86e5e8" />

Step 3: 
<img width="923" height="234" alt="Screenshot 2026-03-08 163819" src="https://github.com/user-attachments/assets/b6d02d73-903d-4dd2-a1bb-bc7991fabec4" />


I would argue that the vulnerability I found would fit into the "Broken Access Control" and "Security Misconfiguration" because of the missing security headers and insufficient access controls and insecure configurations.


Users private information could be stolen and the website owners sued.


To fix this vulnerability, I would implement proper security headers, and use anti-CSRF tokens to verify users are who they claim to be.

Challenge 10: DoS - Quit the Server

Step 1: 
<img width="1181" height="367" alt="Screenshot 2026-03-08 165647" src="https://github.com/user-attachments/assets/0741a3f1-d29e-4cc1-8744-ea55a513c7f0" />


Step 2: 
<img width="950" height="120" alt="Screenshot 2026-03-08 165655" src="https://github.com/user-attachments/assets/8ecabbc8-04e8-4aff-a5eb-b50fc5954745" />

I would argue that the vulnerability I found would fit into the "Broken Access Control" and "Insecure Design" because of the fact their is a "quit" endpoint that can crash the server, and path traversal vulnerability.

The website could be taken down and become a huge loss of money for website owners.

To fix this vulnerability, I would get rid of the unsecure endpoint and implement proper access controls.