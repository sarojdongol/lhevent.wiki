# Please Note:
 use the Sydney region for this build lab.

2. Launch ec2 instance with AMI(**_ami-00e17d1165b9dd3ec_**)

3. Choose an Instance type **(_t2.medium_**)

4. choose default AWS VPC(**_(172.31.0.0/16_**) and select your public subnet(which has route to Internet gateway)

5. Next Add Storage, Change Size of Root Volume to **_20 GB_** and use **_General Purpose SSD_** as volume Type.

6. Next Tags

   Description: Please enter **_lhevent_** as key and **_your name _**as the value

7. Next: Configure Security Group

   Description:
   you need to give security group name, for example sglhevent and description as  "happy sg learning " allowing Inbound 
   access on port 22. Please make sure you choose source type as "# My IP"

8. **Review And Launch, please review all the configuration section and if everything is correct hit Launch. **

9. Now the new screen will pop up, please choose "create a new key pair" and give "Key Pair name". click Download key pair.

10.** Hit Launch Instances**
