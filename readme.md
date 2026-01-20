## **Migration of Traditional Database to AWS RDS**

___


#### INTRODUCTION :

Database migration is the process of **moving data from one database system to another.** Traditional databases may face issues like scalability, high maintenance, and limited availability. Migrating to **AWS RDS (Relational Database Service)** provides a scalable, managed, and secure cloud solution with automatic backups, high availability, and performance optimization.

This project demonstrates how to migrate a **traditional database (like MySQL, Oracle) to AWS RDS** with step-by-step guidance

___

#### OBJECTIVE :


- Understand the process of migrating Traditional database to AWS RDS.
- Learn how to configure and deploy an RDS instance on AWS.
- Perform data migration with minimal downtime.
- Ensure security and best practices during the migration.

____

#### TECHNOLOGIES USED :

- Database: MySQL / Oracle (traditional)
- Cloud Platform: AWS (RDS)
- Linux
- Amazone EC2
- mysqldump

___

#### PROJECT OVERVIEW :

- Set up an AWS RDS instance with the desired database engine.
- Export data from the traditional database.
- Import data into AWS RDS using tools like `mysqldump`
- Test database connectivity and application integration.
- Monitor performance and optimize configurations.
___

#### ARCHITECTURE :

![](./img/RDS.drawio%20(1).png)
___





#### STEP-BY-STEP IMPLEMENTATION :

**Step 1 : Lunch EC2 Instance**

- Login → AWS Console → EC2.

- Launch Instance → choose AMI (OS).

- Select Instance Type →  t3.micro.

- Configure Details → default settings are fine.

- Add Storage → default size.

- Configure Security Group → allow SSH (22) for Linux / RDP (3389) for Windows.

- Review & Launch → create Key Pair.

- Connect → via SSH (Linux) using public IP.


![](./img/Screenshot%202025-12-27%20110909.png)



- **Configure Security Groups** -

Allow EC2 to Access RDS. Check the security group which we attached, the port no for MySQL/Arora and ssh is enable or not. 


| Rule    | Type         | Port | Source             |
| ------- | ------------ | ---- | ------------------ |
| Inbound | MySQL/Aurora | 3306 | EC2 Security Group |
| Inbound | SSH          | 22   | Your IP            |



![](./img/Screenshot%202025-12-27%20110639.png)

____

**Step 2 : Install MySQL** 
```
sudo yum install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb
```
![](./img/Screenshot%202025-12-27%20111801.png)

___

**Step 3 : Create Database**

```
- create database myntra;
- use myntra;
- create table user(id int, name varchar(10), city varchar(10), age int);
- insert into user values(1, "akash", "pune", 25),(2, "saurbh", "satara", 23),(3, "pratik", "pune", 25);
- select * from user;

```
![](./img/Screenshot%202025-12-27%20113851.png) 

____



**Step 4 : Create AWS RDS**
- Log in to AWS Management Console.
- Navigate to RDS → Create database.
- Select your database engine (e.g., MySQL).
- Choose Standard Create, specify instance class, storage, and credentials.
- Configure VPC, Subnet, and Security Group for connectivity.
- Launch the database.

![](./img/Screenshot%202025-12-27%20124029.png)

____

**Step 5 : Database Backup**

- **Use mysqldump Command**-
```
       sudo mysqldump -u root -p mydatabase > mydatabase.sql
```
This command creates a **backup (dump)** of a MySQL database named **mydatabase** and saves it into a file called **mydatabase.sql**. mysqldump takes your entire database and converts it into a text file full of SQL commands.
That file can rebuild your database anywhere — like AWS RDS — just by importing it.

- **Verify Dump Before Migration**-
```
- sudo mysql -h <endpont> -u admin -p
- password
- show databases;
- use myntra;
- show tables;
- exit
```
![](./img/Screenshot%202025-12-27%20114228.png)

____

**Step 6 : Import (Migrate) Data into AWS RDS**

- **Data Migration Command**
 ```
 sudo mysql -h <ENDPOINT> -u admin -p mydatabase < mydatabase.sql
 ```
 These commands allow you to export your existing database, transfer it, and import it into AWS RDS, completing full data migration.

- **View all databases on RDS**

```
- sudo mysql -h <endpoint> -u admin -p
- password
- show databases;
- use myntra;
- show tables;
- select * from user;
```

![](./img/Screenshot%202025-12-27%20114611.png)

___

#### SUMMURY

Migrating a traditional local database to **AWS RDS** using **EC2 as a secure bridge** provides a modern, reliable, and scalable cloud-based infrastructure for applications. 
Migrating to AWS RDS modernizes your data infrastructure, enhances availability & security, and prepares your application environment for future scalability — making it a strong foundation for cloud-based development and deployment.

____

#### CONCLUSION:

You have successfully migrated a **traditional database to Amazon RDS** and connected it through an EC2 instance.
Migrating a traditional database to AWS RDS improves **scalability, security, and maintenance efficiency**. By following this guide, developers and DBAs can achieve a smooth migration process with minimal downtime and ensure the database is fully functional in the cloud.

____