Welcome to the postgres-deployment wiki!

# AWS
## Introduction
This document will take you through steps of creating and configuring the database cluster ( 3 nodes, 1 Master and 2 standby ) in your AWS account. It also provides scripts to deploy EDB tools like Failover Manager, Postgres Enterprise Manager, etc. We have used Terraform for the provisioning of the infrastructure and Ansible for configuration of EDB software on the provisioned nodes.

We have used centos7 as base AMI for the creation of an instance.

## Prerequisite
* Terraform installed on your machine
* Ansible installed on your machine.
* IAM users with programmatic access.
* VPC created on your AWS account in the region of your choice.
* Minimum 3 subnets created in your VPC with public IP auto-enabled.
* Key pair created in advance for ssh
* Subscription for EDB yum repository (If using EDB Postgres)
* Optional IAM role created.

## Install Terraform
You can install terraform by following instructions here. We have tested with terraform version 0.12.18.

## Install Ansible
You can install Ansible by the following the instruction here

## Create an IAM user
You need to create an IAM user with programmatic access. This IAM user we will require to create a resource on your AWS account.
Minimum permission for this IAM user as follows
* To create an instance
* To terminate instance
* Create EIP
* Associate EIP
* Release EIP

Additional permission (optional) to attach the IAM role to the ec2 instance. This IAM role we need in EFM. In the case of failover, we will detach EIP from the master node and attach it to the new master node. 

## Create VPC in your AWS account:
You need to create VPC in advance with a minimum of 3 subnets. We create a resource in these 3 different subnets to achieve high availability.

## PEM file for ssh:
You need to create and download pem file at your local system where you have Terraform and Ansible installed. We need  .pem file absolute path and name in terraform input file.

## Subscription for EDB yum repository:
If you are installing EDB Postgresql you need EDB yum repository credentials to download software. This you have to provide in a terraform input file.

## Create a Database Cluster (3 node - 1Master, 2Standby)
The following steps will create 3 node clusters. 

Download the terraform input file from the git repository. The file will download in the folder. Go inside that folder and edit the file with .tf extension using your favorite editor. 

Each field has its description commented out.
Modify the following **mandatory** fields in the terraform config file.
_instance_type_, 
_ssh_keypair_, 
_ssh_key_path_, 
_subnet_id_,
_dbengine_,
_replication_password_,
_vpc_id_,
_s3bucket_,

Except for subnet_id, all the fields accept a single string value. Subnet_id field requires a list of comma-separated values in the square bracket.
For example: _subnet_id = [“id1”, “id2”, “id3”]_

Along with these mandatory fields, there are **optional fields** that are as follows.
_EDB_yumrepo_username_,
_EDB_yumrepo_password_,
_iam-instance-profile_,
_custom_security_group_id_,
_replication_type_,
_db_user_,
_db_password_,

Terraform config file downloaded has a description of these fields.  Here we are providing a more detailed explanation of these fields.

**_Instance_type_**
AWS gives us the option to select machine type as per your requirements. There is a wide range of instance types you can select and provide in a terraform config file. Terraform will create an instance of that type.
For example: t2.micro, m4.xlarge etc

_**ssh_keypair**_
When you create a key pair in aws, you have to provide the name to that key pair, the same name you have to provide in this field. Please do not include the .pem extension

_**ssh_key_path**_
This is an absolute path of your key pair ended with .pem. Eg /usr/kanchan/pgdeploy.pem
Please make sure you changed permission of this file to either 0400 or 0600 using command chmod 0400 filename.pem

_**subnet_id**_
When you create VPC, you need to create subnets as well. You need to provide ID of those subnets here. For example subnet-20bdsj06b. Make sure this is a public subnet with auto public IP enable setting on. 

_**dbengine**_
We are providing an option to select different DB engines and create a cluster with it. These DB engines are as follows.
* For postgresql version 10             ::   pg10
* For postgresql version 11             ::   pg11
* For postgresql version 12             ::   pg12
* For Enterprise postgresql version 10  ::  epas10
* For Enterprise postgresql version 11  ::  epas11
* For Enterprise postgresql version 12  ::  epas12

_**replication_password**_
We are creating 3 node clusters with replication set up among those. This field will set a replication password for replication role edbrepuser, which we are creating on your behalf and assigning the password of your choice.

_**vpc_id**_
This is the AWS VPC ID you have to provide. Terraform will create a resource in this VPC only.  

_**s3bucket**_
This is s3bucket name which you have to provide for wal archive. We recommend providing this permission using the iam-instance-profile role attached to the instance.

_**EDB_yumrepo_username**_
If you have selected Enterprise PostgreSQL as your DB engine, you need to provide this field. 

_**EDB_yumrepo_password**_
This is a yum repo user password.

_**iam-instance-profile**_
As mentioned above if you are installing EFM, in event of failover a fencing script will execute which will detach and attach EIP from the failed master node to  new master node.

So instance must have permission to disassociate EIP and associate with other instances. As the IAM role is a secure way to provide this permission we recommend creating an IAM role and provide the name of that role. The resource created using terraform will have this role attached after creation.

Again this field is optional and you can leave it blank however you need to provide this permission to the instance.

You can either attach the IAM role or provide access_key secret_key by logging into the instance and run AWS configure command.
You can attach following IAM permission to this role

     {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1578576699220",
            "Action": [
                "ec2:AssociateAddress",
                "ec2:DisassociateAddress"
            ],
            "Effect": "Allow",
            "Resource": "*"
        },
        {
            "Sid": "Stmt1578576863132",
            "Action": [
                "s3:GetObject*",
                "s3:PutObject*"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::bucketname/*"
        }
    ]
}

_**custom_security_group_id**_
You can create a security group in advance and provide its ID here. With this field, we make sure you whitelist the IP of your choice and open ports required for your DB server. If you leave this field blank we will create a new security group on your behalf with the following rules.
Please note if you are creating a custom security group please open below ports.

**Port                                IP-Range**
* 22                -                   0.0.0.0/0
* 5432              -                   0.0.0.0/0
* 5444              -                   0.0.0.0/0
* 7800-7900         -                   0.0.0.0/0

_**replication_type**_
This field will ask you to select replication type, synchronous or asynchronous. By default, this is asynchronous which means if you leave this field blank cluster will create with asynchronous replication type.

_**db_user**_
If you decide to not use default DB username(for Postgresql its postgres and for Enterprise Postgresql its enterprisedb) you can provide the name of dbuser here. We will create a user from this field and assign default password postgres(which you can change later).

_**db_password**_
This is a custom DB password for your dbuser. If you leave this field blank default password will be postgres.

## Deploy 
Once you edit a file and supplied mandatory fields save this file and exit from it.
Before executing this file you need to provide some environmental variable as follows
* export AWS_ACCESS_KEY_ID=Your_AWS_Access_ID
* export AWS_SECRET_ACCESS_KEY=Your_AWS_Secret_Key_ID

This is AWS credentials for creating a resource in your AWS account. Terraform needs this before we execute a terraform config file.
* export PATH=$PATH:/path_of_terraform_binary_file_directory

This is an absolute path of terraform binary file you downloaded while installing terraform.
Once you have done this run following command to run terraform config file

**terraform init**

**terraform apply**

This will prompt you to enter a region where resources are going to be created. Please supply region-name. Make sure you are supplying the same region name where VPC created and provided in the terraform input config file.
This will again prompt you to enter yes to create the resource. Type yes and hit the enter key. This will start the process of creating and configuring the DB cluster.
If process complete you can see the cluster IP address(both public and private)

# SetUp EFM Cluster
## Introduction
In this document, we will walk you through steps of setting up EFM on the cluster which was created earlier. 
Note: Before setting up EFM, you must attach the IAM role or provide access_key/secret_key on the server by running aws configure. In case of failover EFM will run fencing script which will detach and attach EIP from failed master node to new master.
_Please refer “iam-instance-profile” option in Create a Database Cluster (3 node - 1Master, 2Standby)_

## Prerequisite
The DB cluster for which EFM we are going to set must have been created using EDB terraform config file of the DB cluster setup with replication.

## Installation and configuration
Download the terraform input file from the git repository. This will download the directory. Go inside that directory and open an input file in your favorite editor having .tf extension.
Add the below fields in that file. You can read the description of those fields that are commented out.
* EDB_Yum_Repo_Username
* EDB_Yum_Repo_Password
* notification_email_address
* efm_role_password
* db_user

Though you can find field descriptions in the input file, here are detailed explanations for each of the fields.
**EDB_Yum_Repo_Username** and **EDB_Yum_Repo_Password**
This is a mandatory field if you have selected Postgres(pg10,pg11,pg12) as your DB engine. Optional field if you have selected enterprisedb as your dbengine as this field already configured when you have created cluster previously.

_**notification_email_address**_
Provide an email address where you will receive a notification related to your EFM cluster operation.

_**efm_role_password**_
We are creating a separate DB role for EFM operation called edbefm and assigning permission to perform operation require in failover management. In this field, you need to provide a password for this role.

_**db_user**_
If you have created a custom DB user while creating the cluster you need to provide a name for that user. This field we require to create an EFM role as we need to fire create role queries by connecting to DB.
Once you have supplied all these fields save the input file and exit from it.

## Deploy 
Run the following command to start setting up EFM cluster

**terraform init**

**terraform apply**

This will prompt you to confirm the creation of the cluster. Type yes and hit enter to proceed. Once finished you can see resource created messages on your terminal. 

# Create a PEM monitoring server

## Introduction
Pem monitoring server is used to monitor DB servers. In this document, we will walk you through steps of creating PEM monitoring server

## Prerequisite
* VPC already created
* Key pair created
* Subnet created in the VPC

## Installation and configuration
Download the Terraform template from git. This will download the folder. Go inside that folder and open file with .tf extension in your favorite editor.
Supply the below fields in the file.
* instance_type
* custom_security_group_id
* ssh_keypair
* ssh_key_path
* subnet_id
* vpc_id 
* db_password
* region_name

_**instance_type**_
AWS gives us the option to select machine type as per your requirements. There is a wide range of instance types you can select and provide in a terraform config file. Terraform will create an instance of that type.
For example: t2.micro, m4.xlarge etc

_**ssh_keypair**_
When you create a key pair in aws, you have to provide the name to that key pair, the same name you have to provide in this field.

_**ssh_key_path**_
This is an absolute path of your key pair ended with .pem. Please make sure you changed permission of this file to either 0400 or 0600 using command chmod 0400 filename.pem

_**subnet_id**_
When you create VPC, you need to create subnets as well. You need to provide ID of those subnets here. For example subnet-20bdsj06b 

_**db_password**_
This is the PEM server backend DB password you need to supply. We will install Enterprise Postgresql version 11 as backend database to pemserver.

_**custom_security_group_id**_
You can create a security group in advance and provide its ID here. With this field, we make sure you whitelist the IP of your choice and open ports require for your DB server. If you leave this field blank we will create a new security group on your behalf with the following rules.
Please note if you are creating a custom security group please open below ports.

Port                                IP-Range
22                                  0.0.0.0/0
5432                                0.0.0.0/0
5444                                0.0.0.0/0
8443                                0.0.0.0/0

_**vpc_id**_
This is the AWS VPC ID you have to provide. Terraform will create a resource in this VPC only.  

_**region_name**_
This is aws region name where resources are going to be created.

## Deploy 
Once you fill all the details save this file and exit from it.
Run the following command to start creating resources.

**terraform init**

**terraform apply**  

This will prompt you to enter the aws region. Provide region code like us-east-1 and hit enter. The next prompt will ask your confirmation to create the resource. Type yes and hit the enter key. Terraform start creation of your resource and configuration of PEM server will be done using Ansible.
Once this completes you will see Pem server IP as an output displayed on your screen

## Access the PEM server
https://<ip_address_of_PEM_host>:8443/pem

Username: enterprisedb
Password: The DB password you entered in db_password field

# Register PEM Agent with PEM server
## Introduction
To start monitoring DB servers created earlier with PEM monitoring servers we need to register an agent with it. This is pemagent. The following document will explain how we can register a pem agent with a pem server.

## Prerequisite
DB cluster created using terraform config file.
PEM server created with terraform config file.

## Installation & Configuration
Download terraform config file from git repo. This will download a folder where your terraform input file is present. Go inside this directory and open file with .tf extension with your favorite text editor.

Add below fields in the input file.
* EDB_Yum_Repo_Username
* EDB_Yum_Repo_Password
* ssh_user
* ssh_key_path
* dbengine
* db_password
* pem_web_ui_password

_**EDB_Yum_Repo_Username & EDB_Yum_Repo_Password**_
This is EDB yum repository credentials you need to pass if you are using the community version of postgresql that is pg10, pg11, pg12.

_**ssh_user**_
Provide ssh username who is going to perform this activity. Please make sure this user can login using the pem file given in ssh_key_path field.

_**ssh_key_path**_
This is a key pair path for ssh you downloaded earlier.

_**dbengine**_
This is the DB engine(pg10,pg11,pg12,eps10,epas11,epas12) of a remote server.

_**db_password**_
This is the DB password of a remote server.

_**pem_web_ui_password.**_
This is a pem monitoring server DB password. Same we are using for login to UI of pem sever.
Once you are done with editing the file save it and exit from it.

## Deploy 
Run below command to start the process of registering pem agent with pem server

**terraform init**

**terraform apply**

This will prompt you to enter yes. Type yes and hit enter. This will start the process of registering a pem agent with the pem server and in last you will see a resource added message on the display.

# Scale the DB Cluster
## Introduction:
We are providing this option to scale your existing DB cluster. This option will not only expand DB cluster by adding additional replicas to the existing cluster but also register newly-created instances with pem server and add it to EFM cluster as well. High availability is built-in. 

In addition, we are providing an option to create mixed-mode replication type here. This means now you can add a new server in the existing cluster with synchronous replication mode though the previous cluster was asynchronous. 

## Prerequisite:
* DB Cluster set up using EDB terraform config file
* PEM server created using EDB terraform config file
* VPC created on your AWS account in the region of your choice.
* Key pair created in advance for ssh
* Subnet id

## Installation & Configuration:
Download terraform input file from git repository. A folder will download having a terraform input file. Go inside this directory and open file with .tf extension with your favorite text editor.

Add below fields in the input file.
* EDB_yumrepo_username
* EDB_yumrepo_password
* instance_type
* iam-instance-profile
* custom_security_group_id
* subnet_id
* replication_type
* replication_password
* vpc_id 
* notification_email_address
* efm_role_password
* pem_web_ui_password
* db_password

_**Instance_type**_
AWS gives us the option to select machine type as per your requirements. There are a wide range of instance types you can select and provide in terraform config file. Terraform will create an instance of that type.
For example: t2.micro, m4.xlarge etc

_**subnet_id**_
When you create VPC, you need to create subnets as well. You need to provide ID of those subnets here. For example subnet-20bdsj06b 

_**replication_password**_
We are creating 3 node clusters with replication set up among those. This field will set a replication password for replication role edbrepuser, which we are creating on your behalf and assigning the password of your choice.

_**vpc_id**_
This is the AWS VPC ID you have to provide. Terraform will create a resource in this VPC only. 
 
_**EDB_yumrepo_username**_
If you have selected Enterprise PostgreSQL as your DB engine, you need to provide this field.
 
_**EDB_yumrepo_password**_
This is a yum repo user password.

_**iam-instance-profile**_
As mentioned above if you are installing EFM, in event of failover a fencing script will execute which will detach and attach EIP from the failed master node to  new master node.
So instance must have permission to disassociate EIP and associate with other instances. As the IAM role is a secure way to provide this permission we recommend creating an IAM role and provide the name of that role. The resource created using terraform will have this role attached after creation.

Again this field is optional and you can leave it blank however you need to provide this permission to the instance.

You can either attach the IAM role or provide access_key secret_key by logging into the instance and run AWS configure command.

_**custom_security_group_id**_
You can create a security group in advance and provide its ID here. With this field, we make sure you whitelist the IP of your choice and open ports required for your DB server. If you leave this field blank we will create a new security group on your behalf with the following rules.
Please note if you are creating a custom security group please open below ports.

**Port                                IP-Range**
22         -                          0.0.0.0/0
5432       -                          0.0.0.0/0
5444       -                         0.0.0.0/0
7800-7900   -                        0.0.0.0/0

_**replication_type**_
This field will ask you to select replication type, synchronous or asynchronous. By default, this is asynchronous which means if you leave this field blank cluster will create with asynchronous replication type.

_**notification_email_address**_
Provide an email address where you will receive a notification related to your EFM cluster operation.

_**efm_role_password**_
We are creating a separate DB role for EFM operation called edbefm and assigning permission to perform operations required in failover management. In this field, you need to provide a password for this role.

_**db_password**_
This is the DB password of a remote server.

_**pem_web_ui_password.**_
This is a pem monitoring server DB password. Same we are using for login to UI of pem sever.
Once you are done with editing the file save it and exit from it.

## Deploy 
Run below command to start the process of registering pem agent with pem server

**terraform init**

**terraform apply**

This will prompt you to enter a region where resources are going to be created. Please supply region-name. Make sure you are supplying the same region name where VPC created and provided in the terraform input config file.
This will again prompt you to enter yes to create the resource. Type yes and hit the enter key. This will start the process of creating and configuring the DB cluster.

# Vmware (vsphere)
## Introduction:
This document will take you through steps of creating and configuring the database cluster ( 3 nodes, 1 Master and 2 standby ) in the vphere available to you. It also provides scripts to deploy EDB tools like Failover Manager, Postgres Enterprise Manager, etc. We have used Terraform for the provisioning of the infrastructure and Ansible for configuration of EDB software on the provisioned nodes.

We have used centos7 as base AMI for the creation of an instance. 

## Prerequisite:
* Terraform installed on your machine
* Ansible installed on your machine.
* Vmware vsphere access information and rights
* Centos-7 Template created with GNOME configured
* Subscription for EDB yum repository(If using EDB Postgres)
* sshpass installed on your machine 
Mac - sshpass -  brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb)

## Install Terraform:
You can install terraform by following the instruction here. We have tested with terraform version 0.12.18 

## Install Ansible:
You can install Ansible by the following the instruction here

## Subscription for EDB yum repository
If you are installing EDB Postgresql you need EDB yum repository credentials to download software. This you have to provide in a terraform input file.

Create a 3 node DB cluster
## Installation and configuration:
Download the terraform input file from the git repository. The file will download in the folder. Go inside that folder and edit the file using your favorite editor. 

Each field has its description commented out.
* EDB_yumrepo_username
* EDB_yumrepo_password
* dcname
* ssh_user
* ssh_password
* dbengine
* replication_type
* replication_password
* db_user
* db_password
* cpucore
* ramsize
* template_name
* user
* password
* vsphere_server

Though you can find field descriptions in the input file, here are detailed explanations for each of the fields.
_**EDB_Yum_Repo_Username and EDB_Yum_Repo_Password**_
This is a mandatory field if you have selected Postgres(pg10,pg11,pg12) as your DB engine. Optional field if you have selected enterprisedb as your dbengine as this field already configured when you have created cluster previously.

_**dcname**_
This is the name of the datacenter in vmware vsphere.  

_**ssh_password**_
This is a mandatory field. Provide password for the ssh_user.

_**ssh_user**_
This is the optional ssh user name you can provide who will login and configure the EFM cluster. Please note this user must log in with the key pair provided in the ssh_key_path field. 
By default, it is a centos user.

_**dbengine**_
We are providing an option to select different DB engines and create a cluster with it. These DB engines are as follows.
* For postgresql version 10                   ::   pg10
* For postgresql version 11                   ::   pg11
* For postgresql version 12                   ::   pg12
* For Enterprise postgresql version 10  ::  epas10
* For Enterprise postgresql version 11  ::  epas11
* For Enterprise postgresql version 12  ::  epas12

_**replication_password**_
We are creating 3 node clusters with replication set up among those. This field will set a replication password for replication role edbrepuser, which we are creating on your behalf and assigning the password of your choice.

_**db_password**_
This is a custom DB password for your dbuser. If you leave this field blank default password will be postgres.

_**cpucore**_
Provide number of cpu core for your new vm.

_**ramsize**_
Provide ramsize for your new vm.
Once you edit a file and supplied mandatory fields save this file and exit from it.

_**template_name**_
Provide name of template create in vmware vsphere.This is base template with centos 7 ISO image and configured with at least one user.

_**user**_
Provide username of vmware vsphere user.

_**password**_
Provide the password of vmware vsphere username

_**vsphere_server**_
Provide vmware vsphere server address or URL

## Deploy 
Run the following command to start running terraform config file. Make sure you are in the same directory where the terraform input file is present

**terraform init**

**terraform apply**

This will prompt you to enter yes. Type yes and hit enter. This will start the process of creating a cluster. If successful it will display IP’s of 3 node clusters.

# SetUp EFM Cluster
## Introduction
In this document, we will walk you through steps of setting up EFM on the cluster which was created earlier.

## Prerequisite
The DB cluster for which EFM we are going to set must have been created using EDB terraform config file of the DB cluster setup with replication.

## Installation and configuration
Download the terraform input file from the git repository. This will download the directory. Go inside that directory and open an input file in your favorite editor having .tf extension.
Add the below fields in that file. You can read the description of those fields that are commented out.
* EDB_Yum_Repo_Username
* EDB_Yum_Repo_Password
* ssh_password
* ssh_user
* dbengine
* notification_email_address
* efm_role_password
* db_user

Though you can find field descriptions in the input file, here are detailed explanations for each of the fields.
_**EDB_Yum_Repo_Username and EDB_Yum_Repo_Password**_
This is a mandatory field if you have selected Postgres(pg10,pg11,pg12) as your DB engine. Optional field if you have selected enterprisedb as your dbengine as this field already configured when you have created cluster previously.

_**ssh_password**_
This is a ssh_user password to connect vm.

_**ssh_user**_
This is the optional ssh user name you can provide who will login and configure the EFM cluster. By default it is centos. By default, it is a centos user.

_**dbengine**_
This is a mandatory field you need to supply before running a terraform config file.

_**notification_email_address**_
Provide an email address where you will receive a notification related to your EFM cluster operation.

_**efm_role_password**_
We are creating a separate DB role for EFM operation called edbefm and assigning permission to perform operations required in failover management. In this field, you need to provide a password for this role.

_**db_user**_
If you have created a custom DB user while creating the cluster you need to provide a name for that user. This field we require to create an EFM role as we need to fire create role query by connecting to DB.

## Deploy 
Once you have supplied all these fields save input file and exit from it.
Run the following command to start setting up EFM cluster

**terraform init**

**terraform apply**

This will prompt you to confirm the creation of cluster. Type yes and hit enter to proceed. Once finished you can see resource created messages on your terminal. 

# Create a PEM monitoring server
## Introduction
Pem monitoring server is used to monitor DB servers. In this document, we will walk you through steps of creating PEM monitoring server

## Prerequisite
* Terraform installed on your machine
* Ansible installed on your machine.
* Vmware vsphere access rights
* Centos-7 Template created with GNOME configured
* Subscription for EDB yum repository(If using EDB Postgres)

## Installation & Configuration
Download the terraform input file from the git repository. The file will download in the folder. Go inside that folder and edit the file using your favorite editor. 

Each field has its description commented out.
* EDB_yumrepo_username
* EDB_yumrepo_password
* dcname
* ssh_user
* ssh_password
* dcname
* db_password
* template_name
* user
* password
* vsphere_server

_**EDB_Yum_Repo_Username and EDB_Yum_Repo_Password**_
This is a mandatory field. You can register and create  

_**dcname**_
This is the name of the datacenter in vmware vsphere.  

_**ssh_password**_
This is a mandatory field. Provide password for the ssh_user.

_**ssh_user**_
This is the optional ssh user name you can provide who will login and configure the EFM cluster. Please note this user must log in with the key pair provided in the ssh_key_path field. 
By default, it is a centos user.

_**db_password**_
This is the PEM server backend DB password you need to supply. We will install Enterprise Postgresql version 11 as backend database to pemserver.

_**template_name**_
Provide the name of template create in vmware vsphere. This is base template with centos 7 ISO image and configured with at least one user.

_**user**_
Provide username of vmware vsphere user.

_**password**_
Provide password of vmware vsphere username

_**vsphere_server**_
Provide vmware vsphere server address or URL

Once you fill all the details save this file and exit from it.

## Deploy 
Run the following commands 

**terraform init**

**terraform apply**

After this, it will prompt you to enter yes. Type yes and hit enter. This will start the process of creating a cluster. If successful it will display IP of the newly created server.

## Access the PEM server
https://<ip_address_of_PEM_host>:8443/pem

Username: enterprisedb

Password: The DB password you entered in db_password field

# Register PEM Agent with PEM server
## Introduction
To start monitoring DB servers created earlier with PEM monitoring servers we need to register an agent with it. This is pemagent. Following document will explain how we can register a pem agent with a pem server.

## Prerequisite
* DB cluster created using terraform config file.
* PEM server created with terraform config file.

## Installation & Configuration
Download terraform config file from git repo. This will download a folder where your terraform input file is present. Go inside this directory and open file with .tf extension with your favorite text editor.

Add below fields in the input file.
* EDB_Yum_Repo_Username
* EDB_Yum_Repo_Password
* ssh_user
* ssh_passsord
* dbengine
* db_password
* pem_web_ui_password.

_**EDB_Yum_Repo_Username & EDB_Yum_Repo_Password**_
This is EDB yum repository credentials you need to pass if you are using the community version of postgresql that is pg10, pg11, pg12

_**ssh_user**_
Provide ssh username who is going to perform this activity. 

_**ssh_password**_
This is password for ssh_user.

_**dbengine**_
This is the DB engine(pg10,pg11,pg12,eps10,epas11,epas12) of a remote server.

_**db_password**_
This is the DB password of a remote server.

_**pem_web_ui_password.**_
This is a pem monitoring server DB password. Same we are using for login to UI of pem sever.
Once you are done with editing the file save it and exit from it.

## Deploy 
Run below command to start the process of registering pem agent with pem server

**terraform init**

**terraform apply**

This will prompt you to enter yes. Type yes and hit enter. This will start the process of registering a pem agent with the pem server and in last you will see a resource added message on the display.

# Scale up the DB Cluster
## Introduction
We are providing this option to expand your existing DB cluster. This option will not only expand DB cluster but also register newly-created instances with pem server and add it to EFM cluster.
In addition, we are providing an option to create a mixed-mode replication type here. This means now you can add a new server in the existing cluster with synchronous mode. Please note select option synchronous only if your existing cluster is in asynchronous mode. 

## Prerequisite
* DB Cluster set up using EDB terraform config file
* PEM server created using EDB terraform config file
* Vmware vsphere access rights
* Centos-7 Template created with GNOME configured
* Subscription for EDB yum repository(If using EDB Postgres)

## Installation & Configuration
Download terraform input file from git repository. A folder will download having a terraform input file. Go inside this directory and open file with .tf extension with your favorite text editor.

Add the below fields in the input file.
* EDB_yumrepo_username
* EDB_yumrepo_password
* dcname
* ssh_user
* ssh_password 
* dbengine
* replication_type
* replication_password
* db_user
* notification_email_address
* efm_role_password
* pem_web_ui_password
* db_password
* cpucore
* ramsize
* template_name
* user
* password
* vsphere_server

_**dcname**_
This is vmware vsphere datacenter name.

_**ssh_user**_
Provide ssh username who is going to perform this activity. 

_**ssh_password**_
This is password for ssh_user.

_**dbengine**_
We are providing an option to select different DB engines and create a cluster with it. These DB engines are as follows.

* For postgresql version 10                   ::   pg10
* For postgresql version 11                   ::   pg11
* For postgresql version 12                   ::   pg12

* For Enterprise postgresql version 10  ::  epas10
* For Enterprise postgresql version 11  ::  epas11
* For Enterprise postgresql version 12  ::  epas12

_**replicationpassword**_
We are creating 3 node clusters with replication set up among those. This field will set a replication password for replication role edbrepuser, which we are creating on your behalf and assigning the password of your choice.

_**EDB_yumrepo_username**_
If you have selected Enterprise PostgreSQL as your DB engine, you need to provide this field. 

_**EDB_yumrepo_password**_
This is a yum repo user password.

_**replicationtype**_
This field will ask you to select replication type, synchronous or asynchronous. By default, this is asynchronous which means if you leave this field blank cluster will create with asynchronous replication type.

_**dbuser**_
If you decide to not use default DB username(for Postgresql its postgres and for Enterprise Postgresql its enterprisedb) you can provide the name of dbuser here. We will create a user from this field and assign default password postgres(which you can change later).

_**notification_email_address**_
Provide an email address where you will receive a notification related to your EFM cluster operation.

_**efm_role_password**_
We are creating a separate DB role for EFM operation called edbefm and assigning permission to perform operation require in failover management. In this field, you need to provide password for this role.

_**dbpassword**_
This is the DB password of a remote server.

_**pem_web_ui_password.**_
This is a pem monitoring server DB password. Same we are using for login to UI of pem sever.

_**template_name**_
Provide name of template create in vmware vsphere.This is base template with centos 7 ISO image and configured with at least one user.

_**user**_
Provide username of vmware vsphere user.

_**password**_
Provide the password of VMWare vsphere username

_**vsphere_server**_
Provide VMWare vsphere server address or URL

## Deploy 
Once you are done with editing the file save it and exit from it.
Run below command to start the process of registering pem agent with pem server

**terraform init**

**terraform apply**

This will prompt you to enter yes to create the resource. Type yes and hit the enter key. This will start the process of creating and configuring the DB cluster.
