# Using AWS Elastic Beanstalk to Set Up RDS and Access It from an EC2 Instance

## 📌 Project Overview

This project demonstrates how to deploy a web application using AWS Elastic Beanstalk and automatically provision a relational database using Amazon RDS.

The project also shows how to launch a separate EC2 instance within the same VPC and securely connect to the RDS database from that instance.

AWS Elastic Beanstalk simplifies application deployment by automatically managing infrastructure such as EC2 instances, load balancing, scaling, and monitoring.

---

# 🎯 Objective

The objectives of this project are:

* Deploy an application using AWS Elastic Beanstalk
* Automatically create an Amazon RDS database
* Launch an EC2 instance in the same VPC
* Connect to the RDS database from the EC2 instance
* Perform database operations using a database client

---

# 🛠 AWS Services Used

* AWS Elastic Beanstalk
* Amazon EC2
* Amazon RDS (MySQL)
* Amazon VPC
* Security Groups
* AWS Management Console

---

# 🏗 Architecture Overview

The architecture demonstrates application deployment and database connectivity within the same VPC.

Flow:

User → Elastic Beanstalk Application → EC2 Instance → Amazon RDS Database  
                                               ↑  
                                      EC2 Client Instance

---

### 📸 Screenshot

![5](Img/beanstalk_archi.jpeg)

---

# ⚙ Implementation Steps

## Step 1: Create Elastic Beanstalk Application

1. Login to AWS Console
2. Navigate to **Elastic Beanstalk**
3. Click **Create Application**
4. Enter application name
5. Select platform (Python / Node.js / PHP)
6. Choose **Sample Application**

Result:

Elastic Beanstalk automatically deploys the application and creates the environment.

### 📸 Screenshot

![1](Img/beanstalk_env.jpeg)

---

## Step 2: Configure RDS Database

During environment creation:

1. Navigate to **Database Configuration**
2. Select database engine **MySQL**
3. Configure database settings

| Parameter | Value |
|----------|------|
| DB Engine | MySQL |
| Instance Class | db.t3.micro |
| Storage | 20 GB |
| Username | admin |

Result:

Elastic Beanstalk automatically provisions the RDS database.

### 📸 Screenshot
![2](Img/database_connection.jpeg)

---

## Step 3: Launch EC2 Instance

A separate EC2 instance is launched to access the database.

Steps:

1. Go to **EC2 → Launch Instance**
2. Select **Amazon Linux AMI**
3. Choose instance type **t2.micro**
4. Select the **same VPC** as the Elastic Beanstalk environment
5. Configure security groups to allow SSH access

Result:

The EC2 instance launches successfully.

### 📸 Screenshot

![3](Img/ec2_instance.jpeg)

---

## Step 4: Connect EC2 Instance to RDS

SSH into the EC2 instance and install the MySQL client.

Install MySQL client:


### 📸 Screenshot

![4](Img/database_connection.png)

---

# 📊 Results

| Scenario | Result |
|--------|--------|
| Elastic Beanstalk deployment | Successful |
| RDS database creation | Successful |
| EC2 instance launch | Successful |
| Database connection from EC2 | Successful |

The project successfully demonstrates secure communication between EC2 and RDS within the same VPC.

---

# 🔐 Security Considerations

* RDS database is **not publicly accessible**
* Access controlled using **Security Groups**
* EC2 instance allows SSH access only from authorized IP addresses
* Database access is restricted to resources within the VPC

---

# ✅ Conclusion

This project demonstrates how AWS Elastic Beanstalk simplifies application deployment while automatically provisioning infrastructure resources. By integrating Amazon RDS with Elastic Beanstalk and connecting through an EC2 instance, secure and scalable application architecture can be implemented within AWS.

This improves:

* Application deployment automation
* Database management
* Infrastructure scalability
* Secure cloud architecture

---

# 👩‍💻 Author

**Rutuja Thombare**  
DevOps & AWS Intern  
Internship Project 1

---

# 📂 Project Structure
elastic-beanstalk-rds-project
│
├── README.md
└── screenshots
├── beanstalk-environment.jpeg
├── rds-database.jpeg
├── ec2-instance.jpeg
└── database-connection.jpeg
