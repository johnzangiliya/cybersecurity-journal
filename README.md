# cybersecurity-journal
learning diary.

Day 1
	•	Installed Kali Linux.
	•	Learned Linux commands.
	•	Understood file permissions.
  •Completed:
✔ Enabled virtualization
✔ Installed Microsoft Visual C++ Redistributable
✔ Installed Oracle VirtualBox 7.2.12
Objective
	•	Install Oracle VirtualBox.

Environment
	•	HP EliteBook x360 1030 G7
	•	Windows 11
	•	16 GB RAM
	•	237 GB SSD

Problem
	•	VirtualBox required Microsoft Visual C++ Redistributable before installation.

Actions Taken
	1.	Verified virtualization was enabled.
	2.	Downloaded Microsoft Visual C++ Redistributable.
	3.	Installed it.
	4.	Restarted Windows.
	5.	Installed Oracle VirtualBox 7.2.12 successfully.

Result
	•	✅ VirtualBox installed successfully.

Lessons Learned
	•	Always read error messages carefully.
	•	Install software only from official websites.
	•	Solve one problem at a time instead of guessing.

Time Taken
	•	About 1 hour (including Windows Update).
•Problems:
- Missing Visual C++ dependency
- Windows update took longer than expected
- Python bindings warning (optional)

•Lessons:
- Download software only from official websites.
- Read warning messages carefully before assuming something is broken.
- Be patient and troubleshoot one step at a time.
	•	Verified Oracle VirtualBox installation.
	•	Navigated to the Kali Linux download page.
	•	Chose the Pre-built VirtualBox image.
	•	Started downloading the Kali Linux VirtualBox image.
	•	Planned VM configuration: 4 GB RAM, 2 CPU cores.
•	Extracted the Kali Linux VirtualBox image.
	•	Preparing to import the virtual machine into Oracle VirtualBox.

Downloaded Kali Linux VirtualBox image.
	•	Extracted the VM files.
	•	Imported/Opened Kali in Oracle VirtualBox.
	•	Successfully powered on the virtual machine.

Successfully booted Kali Linux inside Oracle VirtualBox.
•KEYWORD
“A good penetration tester is built on strong fundamentals, not just powerful tools.”
Day 2
	•	Learned networking basics.
	•	Understood DNS.
	•	Learned how browsers communicate with servers.
  •Questions i ask myself:
  questions:
	1.	What am I trying to learn?
	2.	Why do I need this information?
	3.	Is this my system, or do I have permission to test it?
	4.	What should I expect to find?
  •Question i’d ask someone under me
Suppose your computer has this result:
What does it mean
22/tcp open ssh
80/tcp open http
443/tcp open https
•Answer
It means Port number 22 is open, and the service listening on that port is SSH (Secure Shell).
It means Port number 80 is open, and it’s serving HTTP, the protocol used for websites.
•	Port: 443
	•	Service: HTTPS
	•	Purpose: Secure (encrypted) websites.

When you see the 🔒 padlock in your browser and the URL starts with https://, your browser is typically communicating over port 443.
I always advice "Do not attack first" it shows professionalism i always observe
•	What services are running?
	•	Which ones are exposed?
	•	Which ones should be there?
	•	Are any unnecessary?

Day 3
	•	Installed Burp Suite.
	•	Intercepted my first HTTP request.
	•	Learned GET vs POST.
	•	Understood HTTP status codes.
•First Burp Mission
I turned on the intercept toggle then i used a sample website to test Burp in action
catch a request before it reaches the website then i inspected it
<img width="1536" height="1152" alt="image" src="https://github.com/user-attachments/assets/7d4c64ca-1039-4239-991c-5bfda73a1d4d" />
 In this scenario its we are asking Burp can you send this request to example.com?”
 Burp replies: "Not until you inspect it"
 The basic HTTP methods are GET/POST
 GET:Recieving Information
 POST:Giving Information
 
  Day 4
	•	Learned cookies.
	•	Learned authentication vs authorization.
	•	Used Burp Repeater.
