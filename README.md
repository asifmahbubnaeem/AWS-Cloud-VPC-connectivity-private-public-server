<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Testing VPC Connectivity

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-connectivity)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

## Testing VPC Connectivity

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-connectivity_8ee57662)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is  AWS's foundational networking service. And it is useful because this is the reason why our resources can be made private or public to the internet. We also set up our own networks' traffic flow/security rules using a VPC

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to set up a VPC and its components using the VPC wizard, and then launched EC2 instances and tested the connectivity between my network resources.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was to run into an error due to a misconfiguration of my private subnets' network ACL.

### This project took me...

This project took me around two hours to complete.

---

## Connecting to an EC2 Instance

Connectivity means getting resources in our network to comminicate with each other, and how well they can deliver data to each other. Without connectivity, resources in our network comminicate and users can not access to our application.

My first connectivity test was whether I could connect to my network's public server the EC2 instance

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-connectivity_88727bef)

---

## EC2 Instance Connect

I connected to my EC2 instance using EC2 Instance Connect, which is a tool provided by Amazon EC2 that allows us to directly access an EC2 instance using the AWS management  console. We no longer need to manage key pairs or use an SSH client to connect. 

My first attempt at getting direct access to my public server resulted in an error, because my private server had a security group that does not allow SSH protocol to connect. So I had to add this. Another issue I was facing that the IAM user I was using did not have the permission for EC2Connect permission, I had to add this to my IAM user from the root user/admin.

I fixed this error by adding a new inbound rule in my private server's security group that allows SSH connection from any where in the world, allowed for all ipv4 IPs.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-connectivity_1cbb1b88)

---

## Connectivity Between Servers

Ping is a tool to test connectivity between two servers and also to check the performance based on the response time. I used ping to test the connectivity between my private and public servers.

The ping command I ran was ping 10.0.1.96 , where 10.0.1.96 was my private ipv4 address of my private server

The first ping returned no replies from the private server. This meant security settings with my private server was blocking inbound/outbound ICMP traffic, which is the traffic type of the ping messages.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-connectivity_defghijk)

---

## Troubleshooting Connectivity

I troubleshooted this by enabling ICMP traffic in my private server's network ACL's and security groups rules. As a bonus, I also made sure the source I defined correctly pointed to my public subnet.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-connectivity_4a9e8014)

---

## Connectivity to the Internet

Curl is a connectivity tool that tests connectivity from a server to another server and retrives data from the target.

I used curl to test the connectivity between my network's public server with public internet. This test would only be successful if my internet gateway, network ACLs, security groups and route tables were set up correctly.

### Ping vs Curl

Ping and curl are different because the return different responses to my public server's terminal. Ping checks the connectivity and the performance based on the response time, curl responded with html data from another server, it also can give data in json or xml format if we send curl request to any public APIs.

---

## Connectivity to the Internet

I ran the curl command 
curl baytal.com (my personal blog)
 which returned returned HTML content of the webpage.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-connectivity_8ee57662)

---

---
