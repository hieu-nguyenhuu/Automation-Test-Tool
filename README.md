# Automation-Test-Tool
## I. General instruction about Tool
- Test tool is a tool designed to support testing devices automatically
- Easy to use, suitable for some departments: RD, FA, Repair,...
- Include some main funtions, such as: Auto test, serial test, cmd test, log realtime, loop test,...
  <img width="499" height="472" alt="image" src="https://github.com/user-attachments/assets/cc9e80b6-f84c-42df-8f6b-a18b6b4ab236" />

## II. Some main functions of Test Tool
### a. Basic test
- If the tool can not load the test plan automatically, first you need to Reload Config
  <img width="800" height="347" alt="image" src="https://github.com/user-attachments/assets/16e4f87a-dc49-4606-a4a0-45b9101bbb35" />
  <img width="936" height="585" alt="image" src="https://github.com/user-attachments/assets/47a9bfc3-8af1-4771-978b-c6b29f315a8c" />
  <img width="1446" height="986" alt="image" src="https://github.com/user-attachments/assets/dc8e3ab2-9555-498c-86c1-60f098726eea" />
- With the app interface as above, before testing you need to pay attention to functions such as:
  - Connect serial port
  - Input some necessary information DSN, PSN (as needed)
  - Select Stop when fail as needed
  - and choose whether to automatically save logs to the app's default folder of not
- Press Start to start testing all the plan
- Or you can choose to test each step individually by double clicking on each step.
- Stop can be selected at any time as needed.
- Necessary information (logs, test results) will be updated visually on the app
  <img width="1445" height="983" alt="image" src="https://github.com/user-attachments/assets/c3e8a4ea-dcdf-4db7-8044-ea57e76b5314" />
- During the test, there will be pop-up windows on the screen to guide the user or for user to confirm whether product is working properly or not,...

  <img width="422" height="286" alt="image" src="https://github.com/user-attachments/assets/68cc3329-ab11-4c96-90b9-32543d206838" />
  <img width="425" height="285" alt="image" src="https://github.com/user-attachments/assets/ca541a1b-ea85-4734-a8c1-8b7d452e2c63" />
  <img width="425" height="389" alt="image" src="https://github.com/user-attachments/assets/a0cdf796-b2a0-45c1-b5a0-c0a51eace32a" />
### b. Read and check uart log
<img width="1124" height="787" alt="image" src="https://github.com/user-attachments/assets/24c67983-7177-4f20-8472-1fe840d02ce8" />
- It is possible to read product Uart logs and send test commands

### c. Other functions
1. File
  - Need to set up some important parameters for testing
  
     <img width="360" height="382" alt="image" src="https://github.com/user-attachments/assets/08dd01df-4809-4cd3-98c9-2130027be40b" />
  - Reload config to reload all configuration as well as test plan
  - Log to open log folder
  - Result is the folder containing the results of taking photos or recording audio
2. Loop test
  - Single loop: loop test 1 command with necessary parameters
   
   <img width="495" height="380" alt="image" src="https://github.com/user-attachments/assets/e34d7fcd-98a5-452f-8662-cb29230bb32c" />
   
  - Test plan loop: Loop all functions in test plan
   
   <img width="373" height="211" alt="image" src="https://github.com/user-attachments/assets/58f159bd-9b84-4b79-abb3-c7806a633239" />
   

## III. Setting test plan for Test Tool
- If users can create automated scripts .py .bat .sh, they can basically do almost everything with the Auto Tool.
- From simple operations such as testing, loop testing to more advanced operations such as taking photos, video streaming, recording, upgrading software,...
- This requires the ability to customize test plan
### a. Test plan format: csv file
### b. Test item setting

## IV. Some advanced functions
  
