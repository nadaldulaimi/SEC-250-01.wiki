## Deliverable 1: Take a screenshot of both renamed TAP adapters similar to the one below

<img width="1029" height="834" alt="image" src="https://github.com/user-attachments/assets/0d3d51b6-a667-4e9c-8018-0c150590a951" />

## Deliverable 2: Take a screenshot of the identical keys in both the server's notepad and the client’s notepad.

The top one is mine (Nad) and the bottom one is Ben's (S).

<img width="1333" height="2000" alt="Untitled design" src="https://github.com/user-attachments/assets/348e3c11-f88e-42d2-a93b-59c57725a0a2" />

## Deliverable 3: Screenshots of both the server and the client VPN config files

<img width="1333" height="2000" alt="Untitled design (1)" src="https://github.com/user-attachments/assets/bf455766-1261-4d20-9ce6-aae22a0c5daf" />

## Deliverable 4: Screenshots of both VPN’s Ethernet adapter names, IPv4 addresses, subnet mask & gateway from the CLI

<img width="1002" height="572" alt="image" src="https://github.com/user-attachments/assets/9beacb42-d252-485f-b630-5e413f6a44c5" />

## Deliverable 5: Screenshots of both successful pings of each other’s VPN IPs via the command window CLI.

<img width="1342" height="588" alt="image" src="https://github.com/user-attachments/assets/2edbdaf5-3c3e-43cf-adc4-565ae16ec239" />

## Deliverable 6: Using the logs from the locations above, answer the following questions, and provide screenshot evidence from the logs for each question.

<img width="1333" height="2000" alt="Untitled design" src="https://github.com/user-attachments/assets/1c1b8cd9-9806-4867-8b19-a3296e2f5107" />


### What time did the VPN tunnel come up? Find the line that shows that the interface was assigned the tunnel IP.

The tunnel came up at 13:49:26, and also previously at 17:12:18. 

### Search for the phrase “Initialization Sequence Completed”. What does this show about the tunnel state?

That phrase means that the tunnel is fully active and ready to pass traffic. It signifies a handshake, authentication, and internal network configurations. 

### Find the bytes sent and received when the client and server pinged each other.

I could not find it in the screenshot.

### Disconnect the VPN. Find the log entries from the disconnection. What is the last log entry before the process exits?

The last entry before the program shut down was at "Mon Mar 30 14:07:00 2026 SIGTERM[hard,] received, process exiting."

### On one of the machines, create another key and change the config file to use that key. What error message appears in the log when you use the wrong key? Where in the handshake does the authentication fail?

I did not reach that part. 

