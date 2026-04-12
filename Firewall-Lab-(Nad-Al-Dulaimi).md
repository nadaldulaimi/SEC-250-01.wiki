## Deliverable 1: Take a snip of the output of the “whoami” command showing the properly renamed system name.

<img width="411" height="313" alt="image" src="https://github.com/user-attachments/assets/e681c4a7-c685-44d6-8c5f-7efa74e55b50" />

## Deliverable 2: Navigate to Windows Defender Firewall -> Advanced Security and locate the TWO newly created ncat inbound rules. Provide snips of both.

<img width="1004" height="432" alt="Screenshot 2026-04-12 170440" src="https://github.com/user-attachments/assets/8034a674-0568-49be-82a6-e8eb97f8c087" />


## Deliverable 3: SNIP a successful ping from Kali to Windows. You might need to change firewall settings on Windows, look into “ICMPv4 echo request” online. Once successful, describe what, if anything, you had to change to allow a successful ping. Why do you have to make that change?

<img width="521" height="563" alt="image" src="https://github.com/user-attachments/assets/8ef48494-ac1e-4296-a1d1-c259a55f7b17" />

### In order to have a succussful ping, you need to turn off "IMCPv4 echo request." This is so the two computers can ping each other. 

## Deliverable 4: Take a screenshot of the results of the command above, showing that in all three domains, the Firewall will log dropped and successful connections.

<img width="1257" height="458" alt="image" src="https://github.com/user-attachments/assets/c8fe5cc8-9fb8-4b01-a9ff-cd4d35ba75f9" />

## Deliverable 5: SNIP the output of your log file, highlight in one color the logs from your pings, highlight the nmap logs in another color.

<img width="809" height="697" alt="image" src="https://github.com/user-attachments/assets/2621b066-725d-4d3b-b208-2df86a5f897c" />

## Deliverable 6: Investigate: Are there any connection attempts in your log file that got dropped? Inspect your firewall rules and see if you can figure out why or why not those connections were dropped. Describe the connection, the relevant rule, and what that means.

### Firewall rule Echo Request - ICMPv4-In was not enabled (Private & Domain)! This means the connections were dropped because they are not enabled. 

## Deliverable 8 (7): Snip the block firewall “blocky” rule.

<img width="1098" height="649" alt="image" src="https://github.com/user-attachments/assets/295c1172-bec7-455f-90e3-45cab00e8951" />


## Deliverable 9: Find the Log entry for this failed connection.

<img width="1151" height="1069" alt="image" src="https://github.com/user-attachments/assets/63fae6fe-a30f-44b3-9e80-3f6003b83f2f" />

## Deliverable 10: Troubleshoot and reflect. If the connection does not work, explain why. Think about what the firewall currently knows about port 8888. Describe what change you made to fix it, and explain why that fix was necessary.

### Unfortuantly, the connection did not work for some reason, I tried changing the port number, 80 to 8888, yet still no luck. Kind of odd honestly. 

## Deliverable 11: Find the entry for the successful connection in your Windows Firewall Logs.

<img width="869" height="42" alt="image" src="https://github.com/user-attachments/assets/5b18310c-6c56-4c4e-aca6-0c44af880559" />
