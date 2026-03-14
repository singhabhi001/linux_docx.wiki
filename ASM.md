Steps needed for the installation of ASM
Creation of Machine

Operation System installation- 7.9 or 9.5(the latest version)

[In 7.9 we will install ASM using asmlibs utiliy]

[In 9.5 or higher we will install ASM using udev]

Prerequisites for Grid

Configure oracle ASM

Install the software

Configure the ASM Disk group

Install the Oracle Software

Install the Database

How to check the Operating System version that is installed?
code: cat /etc/os-release

image
How to check the my name kernel version of this Oracle LINUX?
code: uname -a

or

code: uname -r

image
How to check the number of CPU's?
code: lscpu

image
How to check the memory?
code: free -g

[g is for GB (Giga Bytes) ]

image
As you can see the total memory allocated is 3GB.

Prerequisites for ASM using ROOT user
For logging in as root user code: su root

[password is oracle]

image
1. Preparing your LINUX system for installing Oracle Database 19c
This code is a pre-installation package provided by Oracle to prepare your Linux system for installing Oracle Database 19c (and ASM/Grid as well).

code: yum install -y oracle-database-preinstall-19c

image
2. Installation of Prerequisites of Oracle ASM required since we are using asmlibs utility
code: yum -y install oracleasm*

This will install the oracle ASM support and many libs function. This will also create the libs services

image
3. Installation of Kmod function
code: yum -y install kmod-oracleasm*

image
Creation of necessary users and group for ASM
Open a new tab and make these groups for ASM

code: groupadd -g 54327 asmdba

code: groupadd -g 54328 asmoper

code: groupadd -g 54327 asmadmin

image
Add asmdba as secondary group to Oracle user
code: usermod -a -G asmdba oracle

This command adds the user oracle to the ASM DBA group so that the Oracle database user can access ASM disk groups.

image
Creation of GRID user
code: useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

[-g oinstall indicates primary group and -G dba,asmdba,asmoper,asmadmin,racdba indicates secondary group and grid will be the user.]

image
Set password for Oracle and Grid user
Now we have two users oracle and grid

Setting oracle user password:-
code: passwd oracle Password: oracle

Setting grid user password:-
code: passwd grid Password: oracle

image
Creating directories
We need to create two directories because we have both oracle software and grid software. Grid infrastructure is a software needed for the installation of ASM, plus the database software is needed to create databases. That is why we need two directories to store these two software.

Create the Directories for Oracle Database installation and changing the ownership
code: mkdir -p /u01/app/oracle

code: mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1

code: chown -R oracle:oinstall /u01

image
Create the Directories for Oracle Grid installation and changing the ownership
code: mkdir -p /u01/app/grid/product/19.0.0/grid

code: chown -R grid:oinstall /u01/app/grid

code: chmod -R 755 /u01

image image
Now check the owner of the directories.

code: cd /u01

code: ll

code: cd /app

code: ll

image
Configure oracle ASM
code: oracleasm configure -i

image
Load / initiate Oracle ASM
code: oracleasm init

image
Shutting down mobaxterm

code: init 0  image

Creating Disk
To create database we restart the VMbox in dollar prompt type: reboot

Step 1: Go to the closed VMbox and right click on the machine and then click on setting .

image
Step 2: Go to Storage and in storage go to controller: SATA and click on add Hard Disk.

image
Step 3: A new Hard Disk Selector dialogue box will appear.

image
Next click on Create Disk.

image
Give Disk Size 30 GB and click on the option Pre allocate full size and click on finish.

image
Once the disk is created you will get a dialogue box like this.

image
Click on the non attached disk and click on choose.

image
Then click on OK.

image
Format the newly added disk
Step 1: Restart the VMBox in Mobaxterm login as root user.

code:

su root
Step 2: Now we start formatting the disk.

Write this command to list down all the disk in the servers.

code:

fdisk -l
image
As you can see this is the new 30 GB that we added is named sdb and is under dev.

Step 3: Configuring Oracle ASM.

code:

oracleasm configure -i
The main user of this oracle asm disk will be grid so we put grid. The primary group will be oinstall so we put oinstall. This changes will only affect when we reboot so enter y.

image
Step 4: Now we partition the disk.

code:

fdisk /dev/sdb
Since we are partitioning the new disk in file location /dev/sdb , our code is fdisk /dev/sdb

Screenshot 2026-02-14 214438 Screenshot 2026-02-14 214456
As you can see we are partitioning the disk at 15 gb for each disk.

Checking and creation of disk group.
Checking the disk group

code:

oracleasm listdisks
image
Since we don't have any disk group it is not showing any thing

Reinitialize oracle asm.

code:

oracleasm init
Now the creation of two diskgroup DATA and FRA.

code:

oracleasm createdisk DATA /dev/sdb1
code:

oracleasm createdisk FRA /dev/sdb2
Since we are using this two disks.

image
The 'DATA' and 'FRA' from the code oracleasm createdisk DATA /dev/sdb1 mean diskgroup name and '/dev/sdb1' mean our disk path.

Now check if the disk group has been created or not.

code:

oracleasm listdisks
image
Installing the Grid Infrastructure Binaries
Step 1: Go to the shared location i.e. the software file in Windows in it there is a grid binaries zip file.

code:

df -h
image
code: cd /media/sf_Software

code: ls -ltrh

code: cd Oracle19c

code: ls -ltrh

image
Step 2: Unzip the grid software in Grid home location.

code:

unzip -q -o LINUX.X64_193000_grid_home.zip -d /u01/app/grid/product/19.0.0/grid/
image
Step 3: After your unzipping is done check if your grid directory to check if everything has been done successfully or not.

code: cd /u01/app/grid/product/19.0.0/grid/

code: ls

image
Changing the ownership of Grid
Step 1: Go to grid location after unzip is complete. Change it's ownership from app location.

code: cd /u01/app/

code: chown -R grid:oinstall grid

image image
As you can see my grid directory ownership has been changed.

Step 2: Now to run the GUI we need to login as grid user, and execute a file called gridSetup.sh for the installation of ASM and Grid setup.

Create a new terminal and right click on it to edit terminal, and when you specify user say grid.

image
Now in this new terminal go to grid home location.

code:

cd /u01/app/grid/product/19.0.0/grid/
image
As you can see we have the grid setup file called "gridSetup.sh" here. Now we run it.

code: ./gridSetup.sh

image
Step 3: After the gridSetup.sh file execution a new terminal is opened called "Oracle Grid Infrastructure 19c Installer".

image
In Configuration Options we will select "Configure Oracle Grid Infrastructure for a Standalone Server (Oracle Restart)" and then click Next.

image
In Create ASM Disk Group give Disk group name that you have created. To find out disk group type.

code: oracleasm listdisks

image
Set Data Disk group name as DATA and Redundancy as External.

image
Click on Change discovery path and give the path '/dev/oraclasm/disks/*' and click ok.

image
Select the Disk Path "/dev/oracleasm/disks/DATA" and then click on Next.

image
Next in the Specify ASM Password step, select Use same passwords for these accounts, and then give password and confirm password as oracle.

image
In Specify Management options step we won't select anything and click on Next.

image
In operating system group step we won't configure anything and select Next.

image
In installation location step we won't change anything as Oracle base has already been set and click on next.

image
In root script execution give the password to root user credentials i.e. oracle, but in any other organization we don't have root user password.

[Note:- In this case where we don't know root user password we open another terminal and code root.sh.

Difference between orainstRoot.sh and root.sh? ]

Now the Prerequisite checks are being done, if any warning comes and if they are fixable then select the Check that needs fixing and click on Fix and Check again button. Whatever comes up follow the instructions and fix it.

In Installation Product we can see our installation progress.

Pages 2
Find a page or section…
[Home](https://github.com/Uchiha3000/ASM--Live-Class-/wiki)
[Introduction to ASM](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM)
[Introduction to ASM](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#introduction-to-asm)
[Steps needed for the installation of ASM](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#steps-needed-for-the-installation-of-asm)
[How to check the Operating System version that is installed?](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#how-to-check-the-operating-system-version-that-is-installed)
[How to check the my name kernel version of this Oracle LINUX?](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#how-to-check-the-my-name-kernel-version-of-this-oracle-linux)
[How to check the number of CPU's?](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#how-to-check-the-number-of-cpus)
[How to check the memory?](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#how-to-check-the-memory)
[Prerequisites for ASM using ROOT user](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#prerequisites-for-asm-using-root-user)
[1. Preparing your LINUX system for installing Oracle Database 19c](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#1-preparing-your-linux-system-for-installing-oracle-database-19c)
[2. Installation of Prerequisites of Oracle ASM required since we are using asmlibs utility](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#2-installation-of-prerequisites-of-oracle-asm-required-since-we-are-using-asmlibs-utility)
[3. Installation of Kmod function](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#3-installation-of-kmod-function)
[Creation of necessary users and group for ASM](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#creation-of-necessary-users-and-group-for-asm)
[Add asmdba as secondary group to Oracle user](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#add--asmdba-as-secondary-group-to-oracle-user)
[Creation of GRID user](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#creation-of-grid-user)
[Set password for Oracle and Grid user](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#set-password-for-oracle-and-grid-user)
[Setting oracle user password:-](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#setting-oracle-user-password-)
[Setting grid user password:-](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#setting-grid-user-password-)
[Creating directories](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#creating-directories)
[Create the Directories for Oracle Database installation and changing the ownership](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#create-the-directories-for-oracle-database-installation-and-changing-the-ownership)
[Create the Directories for Oracle Grid installation and changing the ownership](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#create-the-directories-for-oracle-grid-installation-and-changing-the-ownership)
[Configure oracle ASM](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#configure-oracle-asm)
[Load / initiate Oracle ASM](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#load--initiate-oracle-asm)
[Creating Disk](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#creating-disk)
[Format the newly added disk](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#format-the-newly-added-disk)
[Checking and creation of disk group.](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#checking-and-creation-of-disk-group)
[Installing the Grid Infrastructure Binaries](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#installing-the-grid-infrastructure-binaries)
[Changing the ownership of Grid](https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Introduction-to-ASM#changing-the-ownership-of-grid)
Clone this wiki locally
https://github.com/Uchiha3000/ASM--Live-Class-.wiki.git
Footer