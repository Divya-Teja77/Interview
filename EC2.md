**An EC2 instance is not accessible through SSH. How will you troubleshoot?**

**1. What is Amazon EC2? Explain how you have used it in your project.**
Amazon EC2 stands for Elastic Compute Cloud. It is an AWS service that provides resizable virtual servers called instances in the cloud.
In our DevOps environment, we use EC2 instances to host applications and infrastructure tools required for CI/CD pipelines.
For example, we can provision separate EC2 instances for Jenkins, SonarQube and Nexus. We install the required dependencies, configure security groups, attach IAM roles and manage the instances.
We can also automate EC2 provisioning using Terraform instead of creating instances manually through the AWS console.
The main advantage of EC2 is that it provides scalable compute capacity without requiring us to maintain physical servers.

**2. What are the different EC2 instance types? How do you select an instance type?**
AWS provides different EC2 instance families based on workload requirements.
- General Purpose: Used for workloads requiring balanced CPU, memory and networking. Examples: T3, M7.
- Compute Optimized: Used for CPU-intensive applications. Examples: C7.
- Memory Optimized: Used for applications requiring high memory. Examples: R7, X2.
- Storage Optimized: Used for workloads requiring high storage throughput and IOPS. Examples: I4.
- Accelerated Computing: Used for machine learning, graphics and GPU-intensive workloads. Examples: G6, P5.
While selecting an instance type, I consider the application's CPU utilization, memory requirements, network performance, storage requirements and cost.
For example, if I am provisioning a Jenkins server with multiple concurrent build jobs, I would choose an instance with sufficient CPU and memory based on the expected workload.

**3. What are the different EC2 purchasing options?**
AWS provides different purchasing options to optimize infrastructure costs.
1. On-Demand Instances: We pay for compute capacity based on usage without any long-term commitment. These are suitable for unpredictable workloads.
2. Reserved Instances: We commit to a one-year or three-year term to receive discounted pricing for eligible usage.
3. Savings Plans: We commit to a specific amount of compute usage per hour for one or three years.
4. Spot Instances: We use spare AWS capacity at a discounted price, but AWS can interrupt the instance when capacity is needed.
5. Dedicated Hosts: Physical servers are dedicated to a single customer.
6. Dedicated Instances: Instances run on hardware dedicated to a single customer, although host-level control differs from Dedicated Hosts.
In production, I would use On-Demand or Savings Plans for predictable workloads and Spot Instances for fault-tolerant workloads such as batch processing.

**4. Explain the difference between Stop, Start, Reboot and Terminate.**
These are different EC2 instance lifecycle operations.
- Stop: Shuts down the instance. EBS volumes remain available, and compute billing stops, but storage charges continue.
- Start: Starts a previously stopped instance.
- Reboot: Restarts the operating system without going through the normal stop/start lifecycle.
- Terminate: Permanently deletes the instance.
One important difference is that when we stop and start an instance, its automatically assigned public IP address can change. However, the private IP generally remains the same.
If an instance is terminated, its root EBS volume is deleted if the DeleteOnTermination attribute is enabled.
Instance store data is lost when an instance is stopped or terminated.

**5. What is an AMI? How do you use it in real-time projects?**
AMI stands for Amazon Machine Image. It is a template used to aunch EC2 instances.
It contains the operating system, software configuration, root volume information and other launch-related settings.
In real-time projects, suppose I have configured an EC2 instance with Java, Jenkins, Maven and other required dependencies.
Instead of repeating the installation process whenever I need another server, I can create an AMI from the configured instance and launch new instances using that AMI.
This helps maintain consistency across environments and reduces provisioning time.
We can also use AMIs as part of automated infrastructure provisioning and disaster recovery strategies.

**6. What is the difference between AMI and EBS Snapshot?**
An AMI is a complete launch template used to create EC2 instances, whereas an EBS snapshot is a point-in-time backup of an EBS volume.
An AMI can reference one or more EBS snapshots depending on the instance's storage configuration.
For example, if I want to create another EC2 instance with the same operating system and configuration, I use an AMI.
If I only want to back up a particular EBS volume, I create an EBS snapshot.

**7. What is a Security Group? How does it work?**
A Security Group is a virtual firewall associated with an EC2 instance's network interface. It controls inbound and outbound traffic.
Security Groups are stateful, which means if we allow incoming traffic on a particular connection, the response traffic is automatically allowed.
For example, if I have a Jenkins server running on port 8080, I need to allow inbound traffic on port 8080 from the required source IP range.
Similarly, if I want to connect to a Linux EC2 instance through SSH, I need to allow port 22 from an authorized IP address.
Security Groups support allow rules only. We cannot explicitly configure deny rules.

**8. What is the difference between Security Group and NACL?**
Both Security Groups and Network ACLs are used to control network traffic in AWS, but they work at different levels.
Security Groups are associated with EC2 network interfaces, whereas Network ACLs are associated with subnets.
The main difference is that Security Groups are stateful and NACLs are stateless
In Security Groups, if we allow inbound traffic, the corresponding response traffic is automatically allowed.
But in NACLs, we must explicitly configure both inbound and outbound rules because they are stateless.
Another difference is that Security Groups support only allow rules, whereas NACLs support both allow and deny rules.
In practical environments, we generally use Security Groups for instance-level access control and NACLs for subnet-level traffic filtering.

**9. What is the difference between Public IP, Private IP and Elastic IP?**
A Private IP is used for internal communication within a VPC and is not directly reachable over the public internet.
A Public IP is used for communication over the internet, provided the appropriate routing and security configurations are available.
An Elastic IP is a static public IPv4 address allocated to our AWS account.
The automatically assigned public IP can change when an instance is stopped and started, whereas an Elastic IP remains allocated to our account and can be reassociated with another instance or network interface.
We use Elastic IP when an application requires a consistent public IPv4 address.

**10. How does an EC2 instance in a private subnet access the internet?**
An EC2 instance in a private subnet cannot directly access the internet through an Internet Gateway because it does not have a public IP address.
To provide outbound internet connectivity, we configure a NAT Gateway in a public subnet.
The private subnet route table contains a default route pointing to the NAT Gateway.
The NAT Gateway then forwards the traffic through the Internet Gateway.
This allows private EC2 instances to download software updates and access external services without exposing them directly to the internet.

**11. What is the difference between Internet Gateway and NAT Gateway?**
An Internet Gateway allows communication between resources in a VPC and the internet.
A NAT Gateway allows instances in private subnets to initiate outbound internet communication without allowing unsolicited inbound internet connections.
For example, if I have a web server in a public subnet and an application server in a private subnet, the web server can receive internet traffic through the Internet Gateway.
The private application server can access external repositories through a NAT Gateway for software installation and updates.

**12. What is a Key Pair in EC2?**
A Key Pair is used for secure authentication when connecting to an EC2 instance.
It consists of a public key and a private key.
AWS stores the public key on the instance, while we download and securely maintain the private key.
For Linux instances, we use SSH to connect.
ssh -i mykey.pem ec2-user@<public-ip>
We should maintain appropriate permissions on the private key and never share it with unauthorized users.

**13. What is EBS? Explain the different EBS volume types.**
EBS stands for Elastic Block Store. It provides persistent block-level storage for EC2 instances.
Unlike instance store, EBS volumes retain their data independently of the EC2 instance lifecycle, subject to volume deletion and configuration.
AWS provides different EBS volume types:
- gp3 and gp2: General-purpose SSD volumes used for normal application workloads.
- io1 and io2: Provisioned IOPS SSD volumes used for workloads requiring high and consistent IOPS.
- st1: Throughput-optimized HDD used for frequently accessed, throughput-intensive workloads.
- sc1: Cold HDD used for infrequently accessed workloads.
In my environment, I would generally consider gp3 for application servers because it provides a good balance of performance and cost.
For databases requiring high IOPS, I would evaluate io2 based on application requirements.

**14. What is an EBS Snapshot? Why do we use it?**
An EBS Snapshot is a point-in-time backup of an EBS volume.
We use snapshots for backup, recovery and migration purposes.
For example, before performing a major application upgrade or making significant changes to a production server, we can take an EBS snapshot.
If something goes wrong, we can create a new EBS volume from the snapshot and recover the required data.
Snapshots are stored in AWS-managed storage and are incremental after the initial snapshot.

**15. How do you increase the EBS volume size?**
If an EC2 instance is running out of disk space, I can increase the EBS volume size without recreating the instance.
First, I modify the EBS volume size from the AWS console or using AWS CLI.
After the modification, I connect to the EC2 instance and verify the available disk size using:
lsblk
df -h
If the volume contains a partition, I extend the partition.
For example:
sudo growpart /dev/xvda 1
Then I extend the filesystem.
For ext4:
sudo resize2fs /dev/xvda1
For XFS:
sudo xfs_growfs /
Finally, I verify the updated disk space using df -h.
The exact commands depend on the device name, partition layout and filesystem.

**16. What is an IAM Role? Why do we attach it to EC2?**
An IAM Role is an AWS identity that provides temporary permissions to access AWS resources.
We attach IAM roles to EC2 instances when applications running on those instances need to access other AWS services.
For example, suppose an application running on EC2 needs to upload files to an S3 bucket.
Instead of storing AWS access keys inside the application or configuration files, I create an IAM role with the required S3 permissions and attach it to the EC2 instance through an instance profile.
The application can then automatically obtain temporary credentials.
This improves security because we don't need to maintain hardcoded credentials.

**17. What is the difference between IAM User and IAM Role?**
An IAM User represents an identity that can have long-term credentials, whereas an IAM Role provides temporary permissions that can be assumed by trusted identities or AWS services.
For example, if a developer needs AWS console access, we may provide access through an IAM identity.
But if an EC2 instance needs to access S3, we attach an IAM role instead of creating and storing access keys on the instance.
Using IAM roles is a more secure approach for AWS service-to-service communication.

**18. How do you monitor EC2 instances?**
We use Amazon CloudWatch to monitor EC2 instances.
CloudWatch provides metrics such as CPU utilization, network traffic, disk operations and instance status checks.
For example, if CPU utilization continuously increases beyond a defined threshold, we can configure a CloudWatch alarm to trigger an SNS notification.
By default, memory and filesystem utilization are not available as standard EC2 metrics. For those metrics, we install and configure the CloudWatch Agent.
We can also collect application and system logs using CloudWatch Logs.

**19. What are EC2 Status Checks?**
EC2 provides status checks to identify infrastructure-level and instance-level problems.
There are two primary status checks:
System Status Check:
It monitors the underlying AWS infrastructure, such as the physical host, networking and power.
If this check fails, the issue may be related to the underlying AWS infrastructure.
Instance Status Check:
It monitors the operating system and instance-level networking.
For example, an OS-level failure or incorrect network configuration can cause an instance status check failure.
Based on the issue, we can troubleshoot, reboot or recover the instance.

**20. What will you do if CPU utilization of an EC2 instance reaches 100%?**
First, I will check whether the high CPU utilization is temporary or continuously occurring.
I will check CPU metrics in CloudWatch to understand when the issue started.
Then I will connect to the instance and execute:
top
or
ps aux --sort=-%cpu | head
This helps identify processes consuming high CPU.
After identifying the process, I will check application logs and investigate whether there was a recent deployment, configuration change or unexpected workload.
Based on the root cause, I will optimize the application, restart the affected service if necessary or increase the instance capacity.
If the workload is consistently increasing, I will consider horizontal scaling using an Auto Scaling Group.

**21. What will you do if an EC2 instance runs out of disk space?**
First, I will identify which filesystem is full using:
df -h
Then I will identify large directories using:
du -sh /* 2>/dev/null
If application logs are consuming more space, I will check log rotation and remove unnecessary old logs after verifying retention requirements.
If Docker is consuming disk space, I will check:
docker system df
I will clean unused resources carefully.
If the disk space is still insufficient, I will increase the EBS volume size and extend the filesystem.
I will also configure monitoring and disk utilization alarms to prevent the same issue in the future.

**22. Your EC2 instance is running, but you cannot SSH into it. How do you troubleshoot?**
I will troubleshoot this issue step by step.
First, I will verify whether the instance is running and whether both system and instance status checks are passing.
Then I will check the following:
1. Security Group: Verify whether inbound port 22 is allowed from the correct source IP.
2. NACL: Verify inbound SSH and outbound return traffic rules.
3. Route Table: Check whether the instance has the required network route.
4. Key Pair: Verify whether I am using the correct private key.
5. Username: Verify the correct OS username.
6. SSH Service: Check whether the SSH daemon is running.
7. OS Firewall: Check whether firewall rules are blocking SSH.
If normal SSH access is unavailable, I will try Systems Manager Session Manager or EC2 Serial Console, provided the required configurations are available.

**23. What is an Auto Scaling Group?**
An Auto Scaling Group is an AWS service that automatically manages EC2 instance capacity based on defined requirements.
We configure minimum, desired and maximum capacity.
For example:
- Minimum capacity: 2
- Desired capacity: 2
- Maximum capacity: 5
If application traffic increases, Auto Scaling can launch additional EC2 instances based on the configured scaling policy.
If traffic decreases, it can terminate unnecessary instances.
It can also replace unhealthy instances to maintain the desired capacity.
This helps achieve scalability, availability and cost optimization.

**24. What is the difference between Vertical and Horizontal Scaling?**
Vertical scaling means increasing the resources of an existing EC2 instance, such as upgrading from t3.medium to t3.large.
Horizontal scaling means increasing the number of EC2 instances to distribute the workload.
For example, if an application is running on two EC2 instances and traffic increases, we can add two more instances using an Auto Scaling Group.
Horizontal scaling is commonly preferred for highly available applications because it distributes workloads across multiple instances.

**25. What is an Application Load Balancer?**
An Application Load Balancer is a Layer 7 load balancer that distributes HTTP and HTTPS traffic across multiple targets.
It supports:
- Host-based routing.
- Path-based routing.
- SSL/TLS termination.
- Health checks.
- Integration with Auto Scaling Groups.
For example, suppose we have two EC2 instances running the same application.
Instead of allowing users to access individual EC2 instances directly, we place an ALB in front of them.
The ALB distributes incoming traffic across healthy instances.
If one instance becomes unhealthy, the ALB stops routing new requests to that instance based on its health-check configuration.

**26. What is a Launch Template?**
A Launch Template contains the configuration required to launch EC2 instances.
It includes the AMI ID, instance type, key pair, security groups, IAM instance profile, storage configuration and user data.
We commonly use Launch Templates with Auto Scaling Groups.
For example, if we need to launch multiple EC2 instances with the same application configuration, we define the configuration in a Launch Template and associate it with an Auto Scaling Group.
Launch Templates also support multiple versions, which helps manage configuration changes.


**27. Your application is not accessible through the browser, but the EC2 instance is running. What will you do?**
First, I will verify whether the application is running properly on the EC2 instance.
I will connect to the server and check the application service.
For example, if the application is running on port 8080:
sudo systemctl status myapp
sudo ss -tulnp
curl -I http://localhost:8080
If the application is working locally, I will investigate the networking configuration.
I will check whether the Security Group allows inbound traffic on port 8080, whether the instance has the required public connectivity, and whether the NACL and route table are correctly configured.
I will also check OS firewall rules and application logs.
Based on the findings, I will identify whether the issue is application-related or network-related.

**28. How do you deploy an application on EC2 without downtime?**
To achieve zero or minimal downtime, I would use an Application Load Balancer with multiple EC2 instances.
I can implement a rolling deployment or blue-green deployment strategy.
In a rolling deployment, we update instances gradually rather than updating all instances simultaneously.
For example:
1. Remove an instance from serving traffic or put it into the appropriate deployment state.
2. Deploy the new application version.
3. Perform application health checks.
4. Register the updated instance as healthy.
5. Continue the same process with the remaining instances.
6. Monitor the application after deployment.
In blue-green deployment, we maintain two environments: blue represents the current version and green represents the new version.
After validating the green environment, we switch traffic to it.
This reduces deployment risk and provides a rollback option.

**29. Your EC2 instance is frequently getting replaced. How will you investigate?**
If an EC2 instance is frequently getting replaced, I will first check whether it belongs to an Auto Scaling Group.
Then I will check the Auto Scaling activity history to identify why the instances are being terminated.
I will investigate:
- EC2 status check failures.
- Load balancer health check failures.
- Auto Scaling scaling policies.
- CloudWatch alarms.
- Application startup failures.
- Launch Template configuration.
- User data execution failures.
For example, if the application takes longer to start than the configured health-check grace period, Auto Scaling may consider the instance unhealthy and replace it.
I will identify the root cause and adjust the configuration accordingly.

**30. How do you migrate an EC2 instance from one Availability Zone to another?**
An EBS volume cannot be directly attached to an EC2 instance in another Availability Zone.
To migrate an instance, I would follow these steps:
1. Create an AMI from the existing EC2 instance or take the required EBS snapshots.
2. Ensure the image or snapshots are available for launching in the destination Availability Zone.
3. Launch a new EC2 instance in the target Availability Zone using the AMI.
4. Configure the required Security Groups, IAM role and networking.
5. Validate the application and data.
6. Update the load balancer or DNS configuration to route traffic to the new instance.
This approach helps migrate the workload while maintaining the required configuration.

**31. How do you recover an EC2 instance after an operating system failure?**
First, I will check the EC2 system and instance status checks.
If the issue is related to the operating system, I will investigate system logs and boot logs.
If I cannot access the instance, I can use EC2 Serial Console if supported and configured.
If recovery through the existing instance is not possible, I can stop the instance, detach its root EBS volume, attach it to a healthy recovery instance in the same Availability Zone and investigate the filesystem or configuration issues.
After fixing the problem, I can reattach the volume to the original instance.
If necessary, I can launch a replacement instance using a recent AMI or backup.

**32. How do you reduce EC2 infrastructure costs?**
I would start by analyzing instance utilization using CloudWatch and AWS Cost Explorer.
Then I would identify underutilized instances and perform right-sizing.
Other cost optimization methods include:
- Use Savings Plans for predictable workloads.
- Use Spot Instances for interruptible workloads.
- Stop non-production instances outside working hours.
- Configure Auto Scaling.
- Remove unused EBS volumes and unnecessary snapshots after checking retention requirements.
- Select suitable EBS volume types.
- Review instance families and sizes.
The objective is to maintain application performance and availability while avoiding unnecessary infrastructure costs.

**SCENARIO BASED**


**1. Your EC2 instance is showing a Running state, but you are unable to connect through SSH. How will you troubleshoot?**
First, I will check whether the EC2 instance is running and whether the system and instance status checks are passing.

Then I will troubleshoot the connectivity step by step:
1. Verify whether port 22 is allowed in the Security Group.
2. Check whether the inbound rule allows traffic from my current public IP.
3. Verify the subnet's Network ACL rules.
4. Check whether the instance has a public IP and the subnet has a route to the Internet Gateway.
5. Verify that I am using the correct private key and username.
6. Check whether the SSH service is running.
7. Check the OS firewall configuration.
If SSH is still unavailable, I will try Systems Manager Session Manager or EC2 Serial Console, provided they are configured.
Commands:
sudo systemctl status sshd
sudo journalctl -u sshd

**2. Your EC2 instance is showing an Instance Status Check failure. What will you do?**
An Instance Status Check failure generally indicates a problem with the operating system or instance-level networking.
I will investigate whether the instance is experiencing memory exhaustion, kernel issues, filesystem problems or network configuration issues.
I will check:
- EC2 system logs.
- Instance screenshots.
- CloudWatch metrics.
- Recent OS-level changes.
- Kernel and boot-related errors.
If possible, I will use EC2 Serial Console to troubleshoot the operating system.
Depending on the root cause, I may reboot the instance or recover it using an EBS volume backup or AMI.


**3. Your EC2 instance is showing a System Status Check failure. What could be the reason?**
A System Status Check failure generally indicates an issue with the underlying AWS infrastructure rather than the guest operating system.
Possible reasons include:
- Hardware problems.
- Underlying host issues.
- Infrastructure-level network problems.
- Power-related infrastructure issues.
I will check AWS Health Dashboard and EC2 status details.
If the instance supports recovery, I will follow the appropriate recovery procedure. Otherwise, I may stop and start the instance, which can move it to another underlying host, provided the instance configuration permits it.
I will also verify whether the application can be recovered from an AMI or backup if required.

**4. Your EC2 instance suddenly becomes unreachable after a reboot. What will you check?**
I will investigate whether the instance is failing during the boot process.
I will check the system logs, instance screenshot and EC2 Serial Console output.
Possible causes include:
- Incorrect /etc/fstab entries.
- Filesystem corruption.
- Kernel issues.
- Incorrect network configuration.
- Failed system services.
- Insufficient disk space.
If an incorrect filesystem entry is causing boot failure, I can detach the root EBS volume, attach it to a recovery instance, correct the configuration and reattach it.

**5. Your EC2 instance is running, but the application is not accessible. How will you troubleshoot?**
First, I will verify whether the application service is running.
For example:
sudo systemctl status nginx
sudo ss -tulnp
curl -I http://localhost:8080
If the application is working locally, I will investigate the network configuration.
I will check:
- Security Group inbound rules.
- Network ACL rules.
- Route table configuration.
- Public IP or load balancer configuration.
- OS firewall.
- Application port configuration.
I will also check application logs to identify whether the issue is related to the application or infrastructure.

**6. Your EC2 CPU utilization suddenly reaches 100% in production. What will you do?**
First, I will check CloudWatch metrics to understand when the CPU spike started and whether it is continuous or temporary.
Then I will connect to the instance and identify the processes consuming CPU.
top
ps aux --sort=-%cpu | head
After identifying the process, I will check application logs and investigate whether a recent deployment, unexpected traffic or a background process caused the issue.
If it is an application issue, I will coordinate with the development team to identify the root cause.
If the workload has genuinely increased, I will consider increasing instance capacity or implementing horizontal scaling using an Auto Scaling Group.

**7. Your EC2 instance has sufficient CPU, but the application is responding slowly. What will you investigate?**
High application latency does not always mean CPU utilization is high.
I will investigate multiple system resources.
First, I will check memory utilization using:
free -h
top
Then I will check:
- Disk I/O utilization.
- Network latency.
- Application logs.
- Database response time.
- Connection pool utilization.
- External API dependencies.
I will also check whether the application is waiting for database responses or experiencing thread/connection exhaustion.
Based on the findings, I will identify whether the issue is related to the infrastructure, application or dependencies.

**8. Your EC2 instance is running out of memory. How will you troubleshoot?**
First, I will identify the processes consuming the highest memory.
free -h
ps aux --sort=-%mem | head
Then I will check whether the application is experiencing a memory leak or whether the workload has increased.
I will also check swap utilization and system logs for OOM Killer messages.
If the issue is application-related, I will coordinate with the development team to optimize memory consumption.
If the workload genuinely requires additional memory, I will consider upgrading the EC2 instance to a memory-optimized or larger instance type.

**9. Your EC2 instance is frequently experiencing high CPU utilization during business hours. What will you do?**
I will analyze historical CloudWatch metrics to identify the pattern of CPU utilization.
If CPU increases consistently during business hours, it may indicate increased application traffic.
I will correlate CPU metrics with application traffic, request rates and application logs.
If the workload is predictable, I can configure scheduled scaling.
If the workload is unpredictable, I can configure dynamic scaling based on CloudWatch metrics or ALB request metrics.
This helps maintain application performance without unnecessarily running additional instances during low-traffic periods.

**10. Your application is crashing because of memory exhaustion. How will you prevent it?**
I will first investigate the memory consumption pattern and identify whether the application has a memory leak.
I will check system logs for OOM Killer messages and use monitoring tools to understand memory trends.
To prevent recurrence, I will:
- Fix application memory leaks.
- Configure memory monitoring.
- Set CloudWatch alarms.
- Right-size the EC2 instance.
- Configure appropriate application resource limits.
- Use Auto Scaling where suitable.
I would not simply increase instance size without investigating the root cause.
3. EC2 Storage and EBS Scenarios
  
**11. Your production EC2 instance disk utilization reaches 100%. What will you do?**
First, I will identify which filesystem is consuming the disk space.
df -h
Then I will identify large directories:
du -sh /* 2>/dev/null
I will check whether application logs, Docker images, temporary files or unnecessary backups are consuming the space.
If old logs are responsible, I will verify retention requirements and clean them safely.
If Docker is consuming space, I will check:
docker system df
After identifying the root cause, I will clean unnecessary data or increase the EBS volume size and extend the filesystem.
I will also configure disk utilization alerts to prevent recurrence.

**12. You increased the EBS volume from 20 GB to 50 GB, but Linux still shows 20 GB. What will you do?**
Increasing the EBS volume size through AWS does not automatically extend the partition and filesystem inside Linux.
First, I will verify whether the EBS volume modification is complete.
Then I will check the block device:
lsblk
If the partition has not been extended, I will extend it using:
sudo growpart /dev/xvda 1
Then I will resize the filesystem.
For ext4:
sudo resize2fs /dev/xvda1
For XFS:
sudo xfs_growfs /
Finally, I will verify the new capacity:
df -h

**13. You accidentally deleted important files from an EC2 instance. How will you recover them?**
First, I will check whether the files are available in an application backup, EBS snapshot or another backup location.
If an EBS snapshot is available, I can create a new EBS volume from that snapshot.
Then I can attach it to a recovery EC2 instance and recover the required files.
If the files are available in an AMI or another backup system, I can use that as well.
For prevention, I would recommend regular snapshots, backup retention policies and appropriate file permissions.

**14. Can you attach an EBS volume from one Availability Zone to an EC2 instance in another Availability Zone?
Interview answer:**
No. Standard EBS volumes are AZ-specific and can only be attached to EC2 instances in the same Availability Zone.
If I need to use that volume in another Availability Zone, I will create a snapshot of the original volume.
Then I will create a new EBS volume from that snapshot in the target Availability Zone and attach it to the required EC2 instance.

**15. Your EC2 instance is terminated, but you need the data stored in its EBS volume. Is recovery possible?**
Yes, provided the EBS volume was configured to persist after termination.
If the volume's DeleteOnTermination attribute was disabled, the EBS volume remains available after instance termination.
I can identify the volume from the EC2 console and attach it to another compatible EC2 instance in the same Availability Zone.
If the volume was deleted, I will check whether an EBS snapshot or backup is available for recovery.

**16. Your application requires high disk IOPS. Which EBS volume will you select?**
I would evaluate Provisioned IOPS SSD volumes such as io2 based on the application's IOPS, throughput and latency requirements.
For a general-purpose application server, gp3 may be sufficient.
However, for workloads such as high-performance databases requiring consistent and high IOPS, io2 may be more suitable.
I would check actual storage performance metrics before selecting the volume.

**17. Your EC2 instance is unable to access the internet. What will you check?**
First, I will identify whether the instance is in a public or private subnet.
For a public subnet, I will check:
1. Whether the instance has a public IP.
2. Whether the subnet route table has a default route to the Internet Gateway.
3. Whether the Internet Gateway is attached to the VPC.
4. Whether Security Group outbound rules allow traffic.
5. Whether NACL rules allow outbound and return traffic.
For a private subnet, I will verify whether the NAT Gateway is available and whether the route table points to it.
I will also check DNS resolution and OS firewall rules.

**18. Your EC2 instance can ping an external IP address but cannot access websites using domain names. What could be the issue?**
This indicates that internet connectivity may be working, but DNS resolution could be failing.
I will check DNS configuration and test domain resolution.
nslookup google.com
or
dig google.com
I will verify the VPC DNS settings, DHCP options, configured DNS resolver and any OS-level DNS configuration.
If the instance uses a custom DNS server, I will verify whether that server is reachable and functioning properly.

**19. You have an EC2 instance in a public subnet, but it is not accessible from the internet. Why?**
Having an EC2 instance in a public subnet does not automatically guarantee internet connectivity.
I will check the following:
- Whether the instance has a public IPv4 address or Elastic IP.
- Whether the subnet route table has a default route to the Internet Gateway.
- Whether the Internet Gateway is attached to the VPC.
- Whether the Security Group allows the required inbound traffic.
- Whether the NACL allows the required traffic and response traffic.
- Whether the application is listening on the correct port.
- Whether the OS firewall blocks the connection.
I will validate each layer to identify the issue.

**20. Your application server is in a private subnet and needs to download packages from the internet. How will you enable this?**
I will configure a NAT Gateway in a public subnet.
Then I will update the private subnet route table with a default route pointing to the NAT Gateway.
The NAT Gateway must have connectivity through the Internet Gateway.
This allows the application server to initiate outbound internet connections without assigning a public IP address.

**21. Your Security Group allows port 8080, but the application is still not accessible. What will you check?**
Security Group configuration is only one part of network connectivity.
I will verify:
1. Whether the application is listening on port 8080.
2. Whether it is listening on the correct interface and not only localhost.
3. Whether the OS firewall allows port 8080.
4. Whether NACL rules allow the traffic.
5. Whether route table configuration is correct.
6. Whether the instance has the required public connectivity or load balancer configuration.
I will use:
sudo ss -tulnp
curl http://localhost:8080

**22. You need to allow SSH access to an EC2 instance only from your office network. How will you configure it?**
I will configure an inbound Security Group rule allowing TCP port 22 only from the office's public IP address or approved CIDR range.
For example:
Type: SSH
Protocol: TCP
Port: 22
Source: 203.0.113.10/32
I will avoid allowing SSH access from 0.0.0.0/0 because it exposes the SSH port to the entire internet.
For stronger access management, I would consider Systems Manager Session Manager.

**23. Your EC2 instance needs to access an S3 bucket, but you are getting AccessDenied. How will you troubleshoot?**
First, I will verify whether an IAM role is attached to the EC2 instance.
Then I will check whether the role has the required S3 permissions.
I will also verify:
- IAM policy resource ARN.
- S3 bucket policy.
- Explicit deny statements.
- Permission boundaries.
- Organizations SCPs.
- KMS permissions if the bucket uses SSE-KMS encryption.
I will use the AWS CLI to test access:
aws sts get-caller-identity
aws s3 ls s3://mybucket/
I will identify the exact missing permission and update the IAM policy following least-privilege principles.

**24. Your EC2 instance needs access to multiple AWS services. Will you create separate IAM users for each service?**
No. I would generally use an IAM role attached to the EC2 instance.
I will create an IAM role with the necessary permissions for the AWS services the application needs to access.
For example, the role may need access to S3, CloudWatch Logs and Systems Manager.
The application can automatically retrieve temporary credentials through the EC2 instance metadata service.
This avoids storing long-term access keys on the instance.

**25. A developer has accidentally deleted an important EC2 instance. How will you prevent this?**
I would implement multiple levels of protection.
First, I can enable termination protection on critical EC2 instances.
Second, I will configure IAM permissions so that only authorized users or roles can terminate production instances.
Third, I will maintain regular AMI and EBS snapshot backups.
I would also use AWS CloudTrail to track who performed the termination operation and investigate the incident.
Termination protection alone is not sufficient because authorized API operations and certain service-managed operations can still result in termination.

**26. Your application traffic suddenly increases and the EC2 instance cannot handle the load. What will you do?**
First, I will check CPU, memory and network metrics in CloudWatch.
If the instance is under heavy load, I can temporarily perform vertical scaling by increasing the instance size.
However, for production applications, I would prefer horizontal scaling where possible.
I will configure an Auto Scaling Group with minimum, desired and maximum capacity and define scaling policies based on CPU utilization or suitable application metrics.
I will place an Application Load Balancer in front of the instances to distribute traffic.
This improves scalability and availability.

**27. One EC2 instance behind an ALB becomes unhealthy. What happens?**
The Application Load Balancer continuously performs health checks against registered targets.
If one EC2 instance fails its health checks, the ALB stops routing new requests to that unhealthy target.
Traffic is routed to the remaining healthy targets.
If the instances belong to an Auto Scaling Group and the relevant health checks are enabled, Auto Scaling can detect the unhealthy instance and launch a replacement.
I will investigate the unhealthy target's reason, application logs, health-check path, port and response codes.

**28. Your Auto Scaling Group is not launching new EC2 instances even though CPU utilization is high. What will you check?**
I will check whether the scaling policy has been triggered.
Then I will investigate:
1. CloudWatch alarm state.
2. Scaling policy configuration.
3. Minimum, desired and maximum capacity.
4. Service quotas.
5. Available subnet IP addresses.
6. Launch Template configuration.
7. IAM permissions.
8. Instance type availability and capacity.
I will also check the Auto Scaling activity history because it usually provides the reason why an instance launch failed.

**29. Your Auto Scaling Group is continuously launching and terminating instances. How will you troubleshoot?**
This can happen when instances repeatedly fail health checks or cannot start the application successfully.
I will check the Auto Scaling activity history and identify the termination reason.
Then I will investigate:
- EC2 status checks.
- ALB health checks.
- Health-check grace period.
- User data execution.
- Application startup logs.
- Launch Template configuration.
- Scaling policy thresholds.
For example, if the application takes five minutes to start but the health-check configuration considers it unhealthy earlier, instances may repeatedly get replaced.
I will correct the startup or health-check configuration based on the findings.

**30. You need to deploy a new application version without impacting existing users. How will you achieve it?**
I would implement a blue-green or rolling deployment strategy.
For blue-green deployment, I will maintain two environments.
The blue environment hosts the existing application version, and the green environment hosts the new version.
I will deploy and validate the new version in the green environment.
Once all health checks and application validations pass, I will switch traffic using the ALB
If the new version causes issues, I can route traffic back to the blue environment.
This reduces deployment risk and provides a faster rollback mechanism.

**31. You need to launch 20 EC2 instances with exactly the same configuration. How will you achieve this?**
I would create a custom AMI containing the required OS and software configuration.
Then I would create a Launch Template using that AMI and define the instance type, Security Groups, IAM role and storage configuration.
I can use an Auto Scaling Group to launch the required number of instances.
Alternatively, I can use Terraform with count or for_each to provision multiple instances.
This ensures consistency and avoids manually configuring each server.

**32. Your EC2 instance is accidentally terminated. How will you recover the application?**
First, I will check whether an AMI or recent EBS snapshot is available.
If an AMI is available, I can launch a replacement EC2 instance using that AMI.
If the application data is stored on a separate persistent EBS volume, I will check whether that volume survived termination.
Then I will attach the volume to the replacement instance, configure the required networking and IAM permissions, and validate the application.
If the instance was behind a load balancer, I will register the replacement instance and verify its health checks.

**33. You need to migrate an EC2 instance from one AWS Region to another. How will you do it?**
An AMI created in one AWS Region is not automatically available in another Region.
I will create an AMI from the existing EC2 instance and copy that AMI to the destination Region.
Then I will launch a new EC2 instance in the destination Region using the copied AMI.
I will configure the required VPC, subnet, Security Groups, IAM roles and EBS volumes.
Finally, I will validate the application and update DNS or load balancer configuration to direct traffic to the new environment.

**34. Your production EC2 instance is corrupted, and you have a recent AMI. What will you do?**
I will launch a replacement instance using the latest available AMI.
Then I will configure the required networking, IAM role and security settings.
If application data is stored separately from the root volume, I will restore or attach the required data volume.
After launching the replacement, I will perform application health checks and validate the application functionality.
Once everything is verified, I will update the load balancer or DNS to direct traffic to the replacement instance.
These questions are particularly relevant to your Jenkins, Docker and Terraform preparation.


**35. Jenkins is installed on an EC2 instance, but the Jenkins service is not starting. How will you troubleshoot?**
First, I will check the Jenkins service status.
sudo systemctl status jenkins
Then I will check Jenkins logs:
sudo journalctl -u jenkins -n 100
I will investigate possible causes such as:
- Java version incompatibility.
- Port 8080 already being occupied.
- Insufficient memory.
- Disk space exhaustion.
- Incorrect file permissions.
- Plugin-related issues.
After identifying the root cause, I will resolve it and restart Jenkins.
sudo systemctl restart jenkins
Finally, I will verify whether Jenkins is accessible through the browser.

**36. You are unable to connect to Jenkins running on EC2 through port 8080. What will you check?**
I will first check whether Jenkins is running and listening on port 8080.
sudo systemctl status jenkins
sudo ss -tulnp | grep 8080
If Jenkins is listening correctly, I will check the EC2 Security Group and verify whether inbound TCP port 8080 is allowed from the required source.
Then I will check NACL, route table, public IP and OS firewall configurations.
I will also verify whether Jenkins is listening on the correct network interface.

**37. Your Jenkins build is failing because the EC2 instance is running out of disk space. What will you do?**
I will check disk utilization using:
df -h
Then I will identify which Jenkins directories are consuming the space.
For example:
du -sh /var/lib/jenkins/*
I will investigate old build workspaces, archived artifacts, logs and unused Docker images.
After checking retention requirements, I will clean unnecessary data.
I can also configure Jenkins build discarders to automatically remove old builds.
If the disk capacity is insufficient for the workload, I will increase the EBS volume size and extend the filesystem.

**38. Your Docker containers are running on EC2, but the application is inaccessible. What will you check?**
First, I will verify whether the containers are running.
docker ps -a
Then I will check container logs:
docker logs <container-id>
I will verify the port mappings:
docker port <container-id>
I will also check whether the application is listening inside the container and whether the host port is allowed in the EC2 Security Group.
For example, if the container runs on port 3000 and maps to host port 8080, the Security Group must allow the appropriate inbound traffic on port 8080.
I will also investigate container health checks, application configuration and network connectivity.

**39. You need to provision EC2 instances across multiple environments using Terraform. How will you do it?**
I would use Terraform to define reusable infrastructure configurations.
I can use variables to parameterize instance types, AMI IDs, subnet IDs and Security Groups
I can also use Terraform workspaces or separate environment-specific configurations to manage Dev, QA and Production environments.
For example, development may use a smaller instance type, while production may require a larger instance type.
I would store the Terraform state remotely using an S3 backend and configure state locking using the supported locking mechanism.
This helps maintain consistency and avoids manually provisioning instances.

**40. Your EC2 instance is running, but the deployment pipeline cannot connect to it. What will you investigate?**
First, I will identify the connection method used by the pipeline, such as SSH or Systems Manager.
If SSH is used, I will verify:
- Port 22 access in the Security Group.
- Network connectivity between Jenkins and the EC2 instance.
- SSH private key and credentials.
- Correct remote username.
- SSH daemon status.
- NACL and routing configuration.
If Jenkins and the target EC2 instance are in different VPCs or networks, I will also verify the connectivity between those networks.
I will check Jenkins console logs to identify whether the issue is authentication-related, network-related or related to the SSH service.

**41. Your EC2 instance suddenly stops responding, and you cannot reboot it from the OS. What will you do?**
I will first check the EC2 status checks and CloudWatch metrics.
If the instance is unresponsive because of an OS-level issue, I will attempt to access it using EC2 Serial Console if available.
If the issue cannot be resolved, I will follow the approved recovery procedure.
For an EBS-backed instance, I may stop the instance, detach its root volume, attach it to a recovery instance and investigate the filesystem or configuration.
After resolving the issue, I will reattach the volume or launch a replacement instance using a backup.

**42. You have two EC2 instances in different Availability Zones. One AZ experiences an outage. How will your application remain available?**
I would deploy application instances across multiple Availability Zones and configure an Application Load Balancer across those zones.
I would configure an Auto Scaling Group with instances distributed across multiple Availability Zones.
If one AZ becomes unavailable, the load balancer can route traffic to healthy instances in the remaining AZ, subject to capacity and health status.
I would also ensure that the application is not dependent on local data stored only on the affected instance.
For stateful workloads, I would use suitable multi-AZ data services or a properly designed replication and recovery strategy.

**43. Your EC2 instance is showing high network traffic. How will you investigate?**
I will first check NetworkIn and NetworkOut metrics in CloudWatch.
Then I will identify which process or application is generating the traffic.
I can use commands such as:
sudo ss -tunap
I may also use tools such as iftop or nethogs if installed.
I will investigate whether the traffic is due to legitimate application requests, large file transfers, unexpected background processes or suspicious activity.
Based on the findings, I will optimize the application or investigate potential security issues.

**44. Your EC2 instance is running, but it is not responding to health checks from the ALB. What will you do?**
I will first check the target group health status and identify the exact health-check failure reason.
Then I will verify:
1. Whether the application service is running.
2. Whether the configured health-check port is correct.
3. Whether the health-check path exists.
4. Whether the application returns the expected HTTP status code.
5. Whether the EC2 Security Group allows traffic from the ALB Security Group.
6. Whether the application is listening on the correct interface.
For example, if the target group checks /health, but the application returns 404 for that path, the target may be marked unhealthy.
I will correct the health-check configuration or application endpoint and verify target health again.

**45. You have a production EC2 instance that needs an OS patch. How will you perform patching without impacting users?**
I would first identify whether the instance is part of an Auto Scaling Group or load-balanced environment.
If multiple instances are available, I will perform rolling patching.
I will remove one instance from serving traffic, apply the OS patches, reboot if required and validate application health.
Once it becomes healthy, I will continue patching the remaining instances.
I will also take appropriate backups or snapshots before performing critical patching.
For managing patches at scale, I would use AWS Systems Manager Patch Manager.

**46. Your EC2 instance is consuming high costs even though application traffic is low. How will you investigate?**
I will check AWS Cost Explorer to understand which EC2 resources are contributing to the cost.
Then I will compare instance utilization with CloudWatch metrics.
Possible reasons include:
- Oversized instance types.
- Unused running instances.
- Expensive instance families.
- Unattached EBS volumes.
- Unnecessary provisioned IOPS.
- Unused Elastic IP addresses.
- Instances running continuously in non-production environments.
I will right-size instances, automate shutdown schedules for non-production workloads and review suitable Savings Plans.

**47. Your application needs to communicate with a database running on another EC2 instance. How will you configure it securely?**
I will place both instances in the same VPC or configure appropriate private network connectivity between their VPCs.
I will use private IP addresses for communication.
On the database EC2 Security Group, I will allow the database port only from the application server's Security Group.
For example, if MySQL is running on port 3306, I will allow inbound TCP 3306 from the application Security Group rather than allowing access from the entire internet.
I will also ensure that database credentials are stored securely using a suitable secrets management solution.

**48. You need to access an EC2 instance without opening port 22. How will you do it?**
I would use AWS Systems Manager Session Manager.
First, I will ensure that the SSM Agent is installed and running.
Then I will attach an IAM role to the EC2 instance with the required Systems Manager permissions.
The instance must also have network connectivity to the Systems Manager endpoints, either through internet/NAT connectivity or VPC endpoints.
After configuring these requirements, authorized users can connect through the AWS console or AWS CLI without opening SSH port 22.
This improves security and reduces the need to distribute SSH keys.

**49. Your EC2 instance is unable to pull a Docker image from Docker Hub. How will you troubleshoot?**
First, I will check whether the Docker service is running.
sudo systemctl status docker
Then I will check network connectivity:
curl -I https://registry-1.docker.io
I will investigate:
- Internet connectivity.
- NAT Gateway configuration if the instance is in a private subnet.
- DNS resolution.
- Security Group outbound rules.
- NACL rules.
- Docker Hub authentication.
- Docker Hub rate limits.
- Docker daemon logs.
Based on the error, I will fix the network or authentication issue and retry the image pull.

**50. Your production EC2 instance becomes unavailable after a deployment. How will you handle the incident?**
First, I will focus on restoring application availability.
I will check whether the issue is caused by the application deployment, infrastructure or configuration changes.
I will investigate:
- Deployment logs.
- Application logs.
- EC2 status checks.
- CPU, memory and disk metrics.
- ALB target health.
- Recent configuration changes.
If the new deployment is responsible, I will initiate the rollback procedure to the previous stable version.
Once service is restored, I will investigate the root cause and document preventive actions.
