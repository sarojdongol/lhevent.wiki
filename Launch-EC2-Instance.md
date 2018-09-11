1. Please use the Sydney region for this build lab.
2. Launch ec2 instance with AMI(ami-00e17d1165b9dd3ec)
3. Choose an Instance type (t2.medium)
4. choose default AWS VPC((172.31.0.0/16) and select your public subnet(which has route to Internet gateway)
5. Next Add Storage, Change Size of Root Volume to 20 GB and use General Purpose SSD as volume Type.
6. Next Tags

Description: Please enter lhevent as key and your name as the value

7. Next: Configure Security Group

Description:
you need to give security group name, for example: sglhevent and description as  "happy sg learning " allowing Inbound access on port 22. Please make sure you choose source type as "# My IP"

8. Review And Launch, please review all the configuration section and if everything is correct hit Launch. 

9. Now the new screen will pop up, please choose "create a new key pair" and give "Key Pair name". click Download key pair.
10. Hit Launch Instances
