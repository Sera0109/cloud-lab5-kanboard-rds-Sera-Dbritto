# Cloud Computing Lab 5 
# Assignment 1:Kanboard with RDS PostgreSQL

## Objective

To deploy and connect the Lab 4 Kanboard application running on Amazon EC2 to Amazon RDS PostgreSQL and demonstrate all CRUD operations using the deployed database.

## Architecture

Internet  
↓  
Amazon EC2  
↓  
Nginx + PHP-FPM + Kanboard  
↓  
TCP Port 5432  
↓  
Amazon RDS PostgreSQL  
↓  
Kanboard Relational Database

## AWS Services Used

- Amazon EC2
- Amazon RDS PostgreSQL
- Amazon VPC
- AWS Security Groups

## EC2 Application

**Application:** Kanboard

The Kanboard application from Lab 4 is deployed on an Amazon EC2 instance. The application is accessed through the EC2 public URL.

## Database Deployment Steps

1. Created an Amazon RDS PostgreSQL database named `kanboard-lab5-db`.
2. Selected PostgreSQL as the database engine.
3. Created the `kanboard` database.
4. Used the same VPC as the EC2 instance.
5. Set Public Access to **No**.
6. Created a dedicated RDS Security Group named `kanboard-lab5-rds-sg`.
7. Configured the RDS Security Group to allow PostgreSQL TCP port `5432` only from the EC2 Security Group `kanboard-sg`.
8. Enabled RDS encryption using the default AWS-managed KMS key.
9. Set the automated backup retention period to 1 day.
10. Verified that the RDS database became available.

## RDS Database Configuration

- **Database Engine:** PostgreSQL
- **Database Name:** `kanboard`
- **Port:** `5432`
- **Public Access:** No
- **VPC:** Same VPC as EC2
- **Encryption:** Enabled
- **Backup Retention:** 1 day

## Database Schema

The RDS PostgreSQL database contains the Kanboard relational schema with multiple tables, including:

- `projects`
- `users`
- `tasks`
- `comments`
- `settings`
- `groups`

The database therefore satisfies the minimum requirement of two tables.

The schema was verified using the PostgreSQL client with the `\dt` command.

## Database Connection Steps

1. Obtained the RDS PostgreSQL endpoint.
2. Verified connectivity from the EC2 instance to RDS on TCP port `5432`.
3. Installed the PostgreSQL client on the EC2 instance.
4. Connected from EC2 to the RDS PostgreSQL database using `psql`.
5. Verified the database connection using:

   `SELECT current_database(), current_user;`

6. Configured the Kanboard application to use the RDS PostgreSQL database.
7. Updated the Kanboard database configuration with the RDS connection details.
8. Used the following database parameters:

   - `DB_DRIVER`: `postgres`
   - `DB_HOSTNAME`: RDS endpoint
   - `DB_NAME`: `kanboard`
   - `DB_USERNAME`: `kanboard`
   - `DB_PORT`: `5432`

9. Opened the Kanboard application through the EC2 public URL.
10. Verified that the Kanboard application was working with the RDS PostgreSQL database.

## Security Configuration

The RDS Security Group allows PostgreSQL TCP port `5432` only from the EC2 Security Group `kanboard-sg`.

Public access through `0.0.0.0/0` is not allowed.

Therefore, the RDS database is not directly accessible from the public Internet.

## CRUD Demonstration

All CRUD operations were demonstrated through the running Kanboard application.

### Create

Created a project named:

`Lab 5 CRUD Test`

### Read

Opened and viewed the created project through the Kanboard application.

### Update

Updated the project name from:

`Lab 5 CRUD Test`

to:

`Lab 5 CRUD Test Updated`

### Delete

Deleted the project successfully and verified that it was no longer present.

## CRUD Result

| Operation | Result |
|---|---|
| Create | Successfully created a project |
| Read | Successfully viewed the project |
| Update | Successfully updated the project |
| Delete | Successfully deleted the project |

## EC2 Application URL

The Kanboard application is accessed using the public IPv4 address of the EC2 instance.

**EC2 URL:** `http://54.83.92.69/`

## Evidence

The following evidence was collected:

1. EC2 Kanboard application running.
2. RDS PostgreSQL database deployed and available.
3. RDS Security Group showing PostgreSQL port `5432` allowed only from the EC2 Security Group.
4. Successful EC2-to-RDS PostgreSQL connection.
5. RDS database schema showing multiple Kanboard tables.
6. CREATE operation through Kanboard.
7. READ operation through Kanboard.
8. UPDATE operation through Kanboard.
9. DELETE operation through Kanboard.

## Result

The Lab 4 Kanboard application running on Amazon EC2 was successfully connected to Amazon RDS PostgreSQL. The RDS database contains the required relational schema, and database connectivity was verified from the EC2 instance. The RDS Security Group was configured to allow PostgreSQL access only from the EC2 Security Group. All four CRUD operations—Create, Read, Update and Delete—were successfully demonstrated through the running Kanboard application.

# Assignment 2 – DynamoDB CRUD Application

## Objective

The objective of Assignment 2 was to implement the opposite database type used in Lab 4. Since Lab 4 used an SQL database, Assignment 2 uses Amazon DynamoDB (NoSQL).

A separate PHP CRUD application was deployed on the same EC2 instance. The application connects to DynamoDB using an EC2 IAM Role.

## Architecture

Internet
↓
Amazon EC2
↓
Nginx + PHP DynamoDB CRUD Application
↓
EC2 IAM Role
↓
Amazon DynamoDB

## AWS Services Used

* Amazon EC2
* Amazon DynamoDB
* AWS IAM
* Amazon VPC

## DynamoDB Database Deployment

1. Created an Amazon DynamoDB table named `lab5-assignment2-Sera-Dbritto`.
2. Created `id` as the partition key with String (S) type.
3. No sort key was used.
4. Added sample data to the DynamoDB table.
5. Verified that the DynamoDB table was available.

## DynamoDB Table

**Table Name:** `lab5-assignment2-Sera-Dbritto`

**Partition Key:** `id` (String)

The DynamoDB table contains sample data demonstrating five different DynamoDB attribute types.

## Datatypes Used

| Attribute | DynamoDB Type  | Example            |
| --------- | -------------- | ------------------ |
| name      | String (S)     | Assignment2 Test   |
| age       | Number (N)     | 21                 |
| active    | Boolean (BOOL) | true               |
| skills    | List (L)       | Cloud, Python, AWS |
| address   | Map (M)        | Mumbai, India      |

## IAM Security

The EC2 instance uses the IAM role:

`Kanboard-DynamoDB-Role`

The application accesses DynamoDB through the EC2 IAM Role. No AWS access keys or secret keys are hardcoded in the application.

## Application

A PHP-based DynamoDB CRUD application was deployed on the existing EC2 instance.

The application was created in:

`/var/www/dynamodb-app`

The AWS SDK for PHP was installed using Composer.

Nginx was configured to serve the application on port `8080`.

## Database Connection

The PHP application connects to Amazon DynamoDB using the AWS SDK for PHP and the EC2 IAM Role.

The application uses:

* **AWS Service:** DynamoDB
* **Region:** `us-east-1`
* **Table:** `lab5-assignment2-Sera-Dbritto`
* **Authentication:** EC2 IAM Role

The connection was verified from the EC2 instance and the application successfully accessed the DynamoDB table.

## CRUD Demonstration

The application performs all four CRUD operations:

* Create
* Read
* Update
* Delete

### Create

A new DynamoDB record was created through the application.

### Read

The created record was displayed through the application.

### Update

The record age was updated successfully.

### Delete

The record was deleted successfully and verified that it was no longer displayed.

## Application URL

`http://54.83.92.69:8080/`

## Evidence

The following evidence was collected:

* EC2 application running
* DynamoDB table deployed
* Five DynamoDB datatypes
* EC2 IAM Role used for DynamoDB access
* Create operation
* Read operation
* Update operation
* Delete operation

## Result

The DynamoDB database was successfully connected to the PHP application running on Amazon EC2. The application demonstrated all four CRUD operations and the database contained five different DynamoDB attribute types: String, Number, Boolean, List and Map.




