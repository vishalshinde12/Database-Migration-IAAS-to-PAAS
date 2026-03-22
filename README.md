# Database Migration from EC2 (IaaS) to Amazon RDS (PaaS)

## Project Overview 

In this project, we migrate a **MySQL Database** from a self-managed **Amazon EC2 instance (Infrastructure as a Service – IaaS)** to a fully managed **Amazon RDS instance (Platform as a Service – PaaS)**.

This project demonstrates how data can be securely and efficiently transferred from a manually managed database server to a managed cloud database service.

## Project Objectives:

* To undestand the difference between Iaas and Paas 
* Learn how to migrate data from EC2 MySQL to Amazon RDS MySQL
* TUnderstand how Amazon RDS simplifies database management
* Practice real-time cloud database migration

## Steps to do the Project

### Step 1:Create Amazon RDS (Paas)

1. Go to AWS Console --> RDS --> Allow 3306 port number to security group --> Create dabase named as MYNTRA.

![](./Pictures/S1.png)

### Step 2: Create Database on Ec2 (Iaas)

1. Launch an temperory EC2 instance-

![](./Pictures/S2.png)

2. Take access of your EC2 instance-

![](./Pictures/S3.png)

3. Install and start mariadb105-server-

![](./Pictures/S4.png)

4. Go to mysql-

![](./Pictures/S5.png)

 5. create dabase named as Myntra and create table and insert values into table-

![](./Pictures/S6.png)

### Step 3: Extract data from EC2 server and convert into file-

![](./Pictures/S7.png)

### Step 4: Migrate data from Ec2 to RDS

![](./Pictures/S8.png)

### Step 5: Go to your RDS instance

![](./Pictures/S9.png)

### Step 6: Check data from MYNTRA datbase

![](./Pictures/S10.png)


## Conclusion

By using Amazon RDS, we no longer need to handle database maintenance manually.

RDS provides:
* Automatic backups
* Easy scaling
* High availability
* Security management
* Reduced operational overhead

This project helped in understanding practical cloud database migration from IaaS to PaaS and how managed services simplify infrastructure management.
