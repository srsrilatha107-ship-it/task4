# 🔒 Windows Firewall Configuration & Cleanup  

## 📌 Project Description  
This project demonstrates how to configure, test, and restore **Windows Defender Firewall** rules.  
We applied rules to block and allow specific traffic (e.g., Telnet on port 23), tested them using the Telnet client, and finally restored the firewall back to its default state for safety.  

---

## 🛠 Steps Performed  

### 1. Open Windows Firewall  
- Press `Win + R`, type `wf.msc`, and press Enter.  
- This opens **Windows Defender Firewall with Advanced Security**.  

### 2. View Existing Rules  
- Checked **Inbound Rules** and **Outbound Rules** to see the current configuration.  

### 3. Block a Port (Telnet – Port 23)  
1. Right-click **Inbound Rules** → **New Rule**.  
2. Select **Port → TCP → 23**.  
3. Choose **Block the connection**.  
4. Apply to all profiles (Domain, Private, Public).  
5. Name the rule: `Block Telnet Port 23`.  

### 4. Test the Block Rule  
- Open Command Prompt and type:  
  ```cmd
  telnet 127.0.0.1 23
