# SplunK : Insatallation and Setup

## **Objective**  
The objective of this project is to **install and configure Splunk on an Ubuntu machine**. By completing this project, I was able to have Splunk up and running to collect and analyze security logs.

---

## **Lab Setup**  
### **Requirements**  
- **System:** Ubuntu 22.04 / 20.04 (Server or Desktop)  
- **Tools Required:**  
  - **Splunk Enterprise (Free version for local setup)**  
  - **Terminal (Command Line Access)**  

---

## **Steps to Install and Configure Splunk on Ubuntu**

### **Step 1: Download Splunk**
1. Open **Terminal** and download Splunk using `wget`:

   ```
   wget -O splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb "https://download.splunk.com/products/splunk/releases/9.3.0/linux/splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb"
   ```
   <img width="1919" height="1004" alt="image" src="https://github.com/user-attachments/assets/4fad9683-d309-4cec-9899-a3b525d4aff0" />

3. Once downloaded, install Splunk:
```
sudo dpkg -i splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb
```
<img width="1917" height="1008" alt="image" src="https://github.com/user-attachments/assets/7bbea14e-52d9-45d1-9aeb-e16bbfb53a79" />

### Step 2: Enable Splunk as a Service

1. Move to the Splunk installation directory:

```
cd /opt/splunk/bin
```
<img width="1911" height="1006" alt="image" src="https://github.com/user-attachments/assets/b188516c-2ae6-47d1-84e4-8f59061612ed" />

Run this command
```
sudo ./splunk/ stA
```
<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/6183e5fc-9fe8-414e-a1b8-f3bd78113964" />


2. Accept the license agreement and enable Splunk at boot:
```
sudo ./splunk enable boot-start --accept-license
```
<img width="1913" height="1005" alt="image" src="https://github.com/user-attachments/assets/7e3bc65a-67ac-473f-afb5-aa5561f3aee8" />

3. Start Splunk:
```
sudo ./splunk start
```
<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/4b8d1a24-242c-4733-8041-5374bad65552" />

4. When prompted, set up an admin username and password.

### Step 3: How to make it Accessible with your IP
1. Stop splunk:
```
sudo ./splunk stop
```
<img width="1858" height="290" alt="image" src="https://github.com/user-attachments/assets/c6c426c3-0afc-4d5b-877f-8c6dfb4c9fe4" />

2. Navigate to:
  ```
cd opt/splunk/etc/
```
<img width="1855" height="265" alt="image" src="https://github.com/user-attachments/assets/79e690e2-237c-4cff-8d3a-f36b9a256d6a" />

3. Find splunk-launch.conf file and edit

<img width="1856" height="334" alt="image" src="https://github.com/user-attachments/assets/e69b0752-159f-4c3a-afb6-7d8029373b28" />
4. Edit with
 
  ```
nano splunk-launch.conf
```
<img width="1916" height="1006" alt="image" src="https://github.com/user-attachments/assets/05bc8fd3-a9f3-4b90-8693-c0b0bc02b244" />

add this anywhere
 ```
SPLUNK_BINDIP=0.0.0.0 
```
<img width="1919" height="1004" alt="image" src="https://github.com/user-attachments/assets/e5a3e372-4c7f-42db-828f-9436b7eb3e23" />

Navigate back to the splunk bin folder

<img width="1918" height="1010" alt="image" src="https://github.com/user-attachments/assets/c2cc9332-c776-41ea-8796-54ac01c191e9" />

5. Restart your splunk
 ```
sudo ./splunk start
```
<img width="1919" height="1007" alt="image" src="https://github.com/user-attachments/assets/73e88bd4-914e-43ef-8da0-bb32bc0e8afd" />
<img width="1919" height="1003" alt="image" src="https://github.com/user-attachments/assets/ba52b6ff-adcb-41b0-9fec-7e2a20e48dbe" />


### Step 4: Access Splunk Web Interface
1. Open a web browser and go to:
```
http://<your-server-ip>:8000
```
<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/6999d472-68e1-4107-bbde-4d85b5565749" />

2. Log in with the admin credentials created earlier.
   
<img width="1918" height="1009" alt="image" src="https://github.com/user-attachments/assets/a416a0ff-aae6-45c9-bbc1-76934acfc858" />

## Conclusion
✅ Successfully installed Splunk on an Ubuntu machine.  
✅ Configured Splunk as a service and enabled auto-start.  


## Author
Hammed Oluwole
 
