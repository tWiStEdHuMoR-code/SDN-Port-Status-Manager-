Port Status Monitoring Tool (Mininet + POX)
 Problem Statement
In Software Defined Networking (SDN), maintaining network reliability requires monitoring the status of switch ports in real time. Traditional networks lack centralized visibility, making it difficult to detect link failures or port changes efficiently.
This project aims to:
•	Monitor switch port status dynamically
•	Detect events such as port addition, deletion, link up, and link down
•	Log these changes using a centralized controller (POX)

Setup / Execution Steps
1. Prerequisites
•	Ubuntu/Linux system
•	Mininet installed
•	POX controller installed
•	Python (compatible with POX)

2. Project Setup
Step 1: Navigate to POX directory
cd ~/mininet/pox
Step 2: Create the monitoring script
Create a file named:
nano port_monitor.py
Paste the code into the file and save it.

3. Run the Controller
./pox.py port_monitor
Expected output:
Port Monitoring Tool Started 🚀

4. Start Mininet Topology
Open a new terminal and run:
sudo mn --topo single,3 --controller remote
This creates:
•	3 hosts (h1, h2, h3)
•	1 switch (s1)

5. Trigger Port Events
Inside Mininet CLI:
link s1 h1 down
link s1 h1 up

6. (Optional) Test Connectivity
pingall
Note: Ping may fail if no forwarding logic is implemented.

Expected Output
When running the above commands, the POX controller logs:
Port Monitoring Tool Started 🚀
Port 1 DOWN ❌
Port 1 UP ✅
Other possible outputs:
Port X ADDED
Port X DELETED
Proof of Execution
Screenshots / Logs
•	Mininet topology creation
•	Link down and up commands
•	Controller logs showing port status changes

Flow Tables
Flow tables define how packets are forwarded inside a switch.
To view flow tables in Mininet:
sudo ovs-ofctl dump-flows s1
Example output:
cookie=0x0, duration=10.5s, table=0, n_packets=0, actions=CONTROLLER

 Key Concepts Used
•	Software Defined Networking (SDN)
•	OpenFlow Protocol
•	Event-driven programming
•	Network monitoring

Conclusion
This project demonstrates how a centralized SDN controller (POX) can monitor switch port status in real time. It highlights the power of SDN in providing visibility and control over network infrastructure.

Future Improvements
•	Add packet forwarding (L2 learning switch)
•	Store logs in a file
•	Integrate alerts for failures
•	Build a visualization dashboard

 Author
•	Student Name: [Your Name]
•	Project Title: Port Status Monitoring Tool

