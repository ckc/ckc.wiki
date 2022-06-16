# 1: Creating a Basic Environment

## Exercise overview

In this practical exercise, you will build a basic AWS environment. You will create the following resources:

- A highly available virtual public cloud (VPC)
- Public and private subnets
- An Amazon Elastic Compute Cloud (Amazon EC2) instance
- A few other components

### Technical knowledge prerequisites

Remember that this exercise includes *requirements*. They are not task steps. You must know how to create and connect the requested resources.

Similar to the exam exercise, you will be given component names that you must use. To meet the requirements of the exam exercises, it's important to use the resource names that are provided to you.



---

## Task 1: Creating the VPC

The VPC has the following requirements.

- **Resource name:** `pract-vpc`
- **Region**: Use the value of **Region** located to the left of these instructions

___

## 2: Configuring the internet gateway

The internet gateway has the following requirements.

- **Resource name:** `pract-vpc`
- **Region**: Use the value of **Region** located to the left of these instructions

___

## 3: Creating the subnets

The subnets have the following requirements.

- **Total count:** Four subnets across two Availability Zones
- **Availability Zone-a resource names:**

    - `Public 1`
    - `Private 1`

- **Availability Zone-b resource names:**

    - `Public 2`
    - `Private 2`

___

## 4: Configuring the route table

The route table has the following requirements.

- **Resource name:** `pract-rtb`
- **VPC:** `pract-vpc`
- **Necessary route:** Internet gateway
- **Attached to:**

    - `Public 1`
    - `Public 2`

___

## 5: Creating the EC2 instance and security group

The EC2 instance and security group have the following requirements.

- **EC2 instance resource name:** `new-instance`
- **Amazon Machine Image (AMI):**

    - *Amazon Linux 2 AMI (HVM), SSD Volume Type*
    - *64-bit (x86)*

- **Instance type:** *t2.micro*
- **VPC:** *pract-vpc*
- **Subnet:** *Public 1*
- **Public IP address:** Yes
- **Security group resource name:**

    - **Resource name -** `pract-sg`
    - **Rule -** Allows `HTTP/80`

- **User data:**

    ```bash
    #!/bin/bash
    yum update -y
    amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
    yum install -y httpd mariadb-server
    systemctl start httpd
    systemctl enable httpd
    usermod -a -G apache ec2-user
    chown -R ec2-user:apache /var/www
    chmod 2775 /var/www
    find /var/www -type d -exec chmod 2775 {} \;
    find /var/www -type f -exec chmod 0664 {} \;
    echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
    ```

- **Key pair:** Proceed without a key pair

## 6: Verifying the deployment

Verify that you can see the Apache test page by using the public IPv4 address of the address. **Example:** *http://192.168.2.0*
