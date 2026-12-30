
**What is Amazon EC2?**
Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides scalable virtual servers in the cloud.
It allows us to launch virtual machines called EC2 instances and use them to host applications, websites, databases and other workloads.
As a DevOps engineer, we primarily use EC2 for:
- Hosting applications.
- Deploying microservices.
- Setting up Jenkins, SonarQube and Nexus servers.
- Running Docker containers.
- Configuring Kubernetes worker nodes.
- Setting up monitoring tools.
- Building CI/CD infrastructure.
Key benefits:
1. Scalability – Increase or decrease computing capacity.
2. Flexibility – Choose CPU, memory and storage.
3. High availability – Deploy instances across multiple Availability Zones.
4. Security – Integrate with IAM, Security Groups and network controls.
5. Pay-as-you-go pricing.

**What are the different EC2 instance types**
Instance family               	Purpose	                              Example
General Purpose                	Balanced CPU and memory	              T3, T4g, M7
Compute Optimized	              CPU-intensive applications	          C7, C8
Memory Optimized	              Memory-intensive applications	        R7, X2
Storage Optimized	              High I/O workloads	                  I4, Im4gn
Accelerated Computing	          GPU and ML workloads	                P5, G6

Interviewer: You need to host a Jenkins server. Which EC2 instance would you select?
Answer:
I would initially consider a general-purpose instance such as T3 or M7, depending on the workload.
If Jenkins is running multiple parallel builds and requires more CPU, I would consider a compute-optimized instance.
The final selection depends on build concurrency, memory utilization and workload metrics.

**What is the difference between stopping, rebooting and terminating an EC2 instance?**
Stopping an instance shuts down the operating system and releases the underlying compute capacity. However, EBS volumes remain attached unless separately deleted.
Rebooting restarts the operating system while keeping the instance on the same host in normal circumstances. Its associated instance identity and networking configuration are retained.
Terminating permanently deletes the instance, and its root EBS volume is deleted if the DeleteOnTermination attribute is enabled.
One important difference is that when we stop and start an EC2 instance, its automatically assigned public IPv4 address can change. If we need a static public IP, we can associate an Elastic IP.

Scenario follow-up:
Interviewer: What happens if you terminate an EC2 instance accidentally?
I would first check whether the root EBS volume was retained. If an AMI or EBS snapshot is available, I can launch a replacement instance using the backup. I would also check whether application data was stored separately on persistent volumes.

**. What is the difference between On-Demand, Reserved Instances and Spot Instances?**
These are different EC2 purchasing options.
On-Demand: We pay based on usage without making a long-term commitment. I would use it for temporary workloads or unpredictable traffic.
Reserved Instances: We commit to a one-year or three-year term in exchange for discounted pricing. This is useful for predictable workloads.
Spot Instances: We use spare AWS capacity at significantly reduced prices, but AWS can interrupt the instances when capacity is needed.
In production, I would use Spot Instances for fault-tolerant workloads such as batch processing or distributed workers, where interruptions can be handled.
For critical application servers, I would generally use On-Demand or a suitable Savings Plan or Reserved Instance commitment.

**What is an AMI? How is it different from an EBS snapshot?**
An AMI is a template used to launch EC2 instances. It contains the operating system, installed software, configurations and block device mappings required to launch an instance.
An EBS snapshot, on the other hand, is a point-in-time backup of an individual EBS volume.
For example, suppose I have configured an EC2 instance with Java, Docker and Jenkins.
If I want to launch multiple instances with the same configuration, I can create an AMI and use it to launch new instances.
If I only need to back up the data stored on a particular EBS volume, I can create an EBS snapshot.
An AMI can reference multiple EBS snapshots when the instance has multiple EBS-backed volumes.

**Explain the different EBS volume types. How do you select one?**
EBS provides different storage types based on performance requirements.
- gp3: General-purpose SSD. Suitable for application servers and most workloads.
- gp2: Previous-generation general-purpose SSD.
- io2: Provisioned IOPS SSD for high-performance workloads such as critical databases.
- io1: Previous-generation Provisioned IOPS SSD.
- st1: Throughput-optimized HDD, suitable for sequential workloads.
- sc1: Cold HDD, suitable for infrequently accessed data.
For example, if I am configuring a Jenkins server, I would generally consider gp3 because it provides a good balance of performance and cost.
For a database requiring consistently high IOPS, I would evaluate io2.
My selection would depend on IOPS, throughput, latency, capacity and cost requirements

**. An EC2 instance is running, but the disk is full. How will you resolve it?**
First, I would connect to the instance and identify which filesystem is consuming the available space.
df -h
Then I would identify large directories.
du -sh /*
If application logs or temporary files are consuming space, I would investigate whether they can be safely cleaned up or archived.
If additional storage is required, I would increase the EBS volume size from the AWS console or CLI.
After increasing the volume, I would extend the partition and filesystem inside the operating system.
For example, for an XFS filesystem:sudo xfs_growfs /
I would verify the updated capacity using df -h.
Important interview point: Increasing EBS volume size at the AWS level does not automatically extend the filesystem inside Linux.

**Can we attach an EBS volume from one Availability Zone to an instance in another Availability Zone?**
No. An EBS volume is AZ-specific and can only be attached to instances in the same Availability Zone.
If I need to use the volume in another AZ, I would create a snapshot of the existing volume and create a new EBS volume from that snapshot in the target AZ.
Then I can attach the newly created volume to an EC2 instance in that AZ.

**Explain how Security Groups work.**
A Security Group acts as a virtual firewall for EC2 instances and their network interfaces.
It controls inbound and outbound traffic based on configured rules.
Security Groups are stateful, meaning if an incoming request is allowed, the corresponding response traffic is automatically allowed.
They support allow rules only; they do not support explicit deny rules.
For example, if I have a Jenkins server running on EC2, I can configure:
- Port 22 for SSH access from trusted IPs.
- Port 8080 for Jenkins access from an approved network.
- Port 443 for HTTPS traffic.
In production, I would avoid allowing SSH from 0.0.0.0/0 and restrict access to authorized sources.

**What is the difference between Security Groups and Network ACLs?**
Both Security Groups and Network ACLs provide network-level security, but they work at different levels.
Security Groups are associated with network interfaces and act as stateful firewalls.
Network ACLs are associated with subnets and act as stateless firewalls.
Security Groups support allow rules only, whereas NACLs support both allow and deny rules.
Another important difference is that NACL rules are evaluated in numerical order, and the first matching rule is applied.
For example, if traffic is allowed in the Security Group but denied by the NACL, the traffic will still be blocked.

**An EC2 instance is not accessible through SSH. How will you troubleshoot?**
