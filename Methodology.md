# Methodology

***
## Experimental Environment: 
We will be using a pool of virtual machines to simulate our ransomware attack. We will have 2 VMs representing the important network systems belonging to the organisation, against which we can run attacks. There will be another device belonging to the adversary, from which we can demonstrate how social engineering can be used to infect an organization's network.

## Devices: 

| Device Classification | Device Name | Operating System | IP | 
|--------|--------|-----|------|
| Organisation System | Target-Weak | Windows 11 Workstation | 192.168.1.2/24 |
| Organisation System | Target-Hardened | Kali Linux 2025 Workstation | 192.168.1.3/24 |
| Organisation System | Wazuh-Monitor | Ubuntu 24.04 LTS Workstation | 192.168.1.10/24 |
| Adversary System | Kali-Attacker | Kali Linux 2025 Workstation | 192.168.2.2/24 | 

## Our Goals
Our goal is to create a simulation of a ransomware attack to analyze the effects of the attack and how it may impact organizations and enterprises. The simulation will be the main part of this project. We will create a closed environment where an adversary's device can simulate ransomware attacks on different devices or parts of the network.  

## So what will we do?
1. Obtain information and recommendations from those within the industry
2. Obtain a secure environment to perform tests in
3. Configure our tesing environment
4. Create our ransomware script
5. Test our script against our isolated environment
6. Observe results and repeat tests
7. Analyze results to compile into a paper summarizing our ransomware attack simulation
8. Demonstrate our test
9. Present results of solutions and research