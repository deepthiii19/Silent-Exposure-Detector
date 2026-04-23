Silent Exposure Detector  

Description
Silent Exposure Detector is a lightweight cybersecurity tool that scans a system using Nmap to identify open ports and running services.  
It analyzes the results and presents them in a simple format to show what information is visible to an attacker during the reconnaissance phase.

Objectives
- To detect open ports and services in a system  
- To analyze potential security risks  
- To simplify complex scan results  
- To create awareness about system visibility  

 
Key Concept
Before launching an attack, hackers perform reconnaissance to gather information about a system.  
This tool simulates that phase and helps users understand how exposed their system is.


Features
- Automated port scanning using Nmap  
- Identification of open ports and services  
- Risk classification (Low / Medium / High)  
- Security score generation  
- Simple and easy-to-use terminal interface  

 Technologies Used
- Kali Linux  
- Nmap  
- Python  

Working Process
1. User enters the target IP address  
2. The tool runs an Nmap scan  
3. Scan results are collected  
4. Risky ports are identified  
5. A security score is calculated  
6. Final report is displayed  

How to Run
```bash
python3 silent_exposure_detector.py
