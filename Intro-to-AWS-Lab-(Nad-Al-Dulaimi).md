## Deliverable 1: Submit a screenshot of the successful webpage.
<img width="729" height="128" alt="Screenshot 2026-04-13 135638" src="https://github.com/user-attachments/assets/de587890-7b4e-4119-b548-f4eff7cabc18" />

## Deliverable 2 & 3: Submit a screenshot of your webpage with HTTPS running & Find the details of your self-signed cert in the browser and submit a screenshot.
<img width="916" height="757" alt="Screenshot 2026-04-13 141255" src="https://github.com/user-attachments/assets/7f5d0a5c-da55-42b2-810e-825619336b0c" />

## Deliverable 4: Snip a screenshot of the attempted attack.
<img width="966" height="132" alt="image" src="https://github.com/user-attachments/assets/00009ed6-80b5-46c5-b276-ccde52290fa7" />

## Deliverable 5: Take a screenshot of the attempted attack.
<img width="968" height="134" alt="image" src="https://github.com/user-attachments/assets/a51c144d-1b39-4ccd-8aae-1f62c739bc8c" />

## Deliverable 6: Take a screenshot of the attempted attack.
<img width="967" height="134" alt="image" src="https://github.com/user-attachments/assets/eea6e45f-e9ad-4ab9-a11b-576508f34d4a" />

## Deliverable 7: Take a screenshot of both searches.
<img width="923" height="122" alt="image" src="https://github.com/user-attachments/assets/0cde5952-03f4-4aaf-8f21-584757b66685" />
<img width="1273" height="1029" alt="image" src="https://github.com/user-attachments/assets/8cdc27cd-c042-40e2-819e-52a1173976aa" />

## Deliverable 8: Do some research. What are both of the commands doing?

## Deliverable 9: Take a screenshot of the log for each attack type attempted.
<img width="1256" height="337" alt="image" src="https://github.com/user-attachments/assets/359a46a0-ea8e-4e51-bc71-2097437aada7" />
<img width="1277" height="634" alt="image" src="https://github.com/user-attachments/assets/20f96774-68c1-4502-8d2d-dfb0ee77cffc" />
<img width="1261" height="548" alt="image" src="https://github.com/user-attachments/assets/ac19e0b4-3c9a-48a0-a068-535cfa674a3c" />

## Deliverable 10: I'll just take the L ;p

## Deliverable 11: Answer the following questions:

### What is the difference between a WAF and a traditional firewall? What layer of the network model does each operate at?

A WAF, or Web Application Firewall, operates at Layer 7 (Application) and inspects the actual content of both HTTP/HTTPS requests, such as headers, URLs, and POST data, to detect any malicious web-specific attacks. A traditional firewall operates at Layer 3 (Network) and filters traffic based on IP addresses, ports, and protocols.

### ModSecurity uses signature-based detection. What are the limitations to this approach? What kind of attacks might slip through?

Signature-based detection can only catch attacks it already has rules for. This means if you were to create a new rule, zero-day attacks will not occur. Hackers can also evade it by slightly changing their payloads to avoid matching known patterns. If the attacks were to slip through, they can be novel exploit techniques, heavy payloads, slow attacks, and logical flaws that don't look malicious on their own. Like Stuxnet for example (not used in this lab).

### How does what you saw in the modsec_audit.log compare to what you’ve seen in previous labs?

In the Firewall Lab, I was able to see attacks succeed or go unlogged. In the modsec_audit.log, I can see that it actively detected and blocked many types of attacks, such as JavaScript (Image 1), the credential file (image 2), and AWS credentials (image 3). Good news is, it returned a 403 forbidden requests.





