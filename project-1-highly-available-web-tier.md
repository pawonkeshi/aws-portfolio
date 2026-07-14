# Highly-Available Web Tier on AWS

A load-balanced, auto-scaling web application built on a custom-designed VPC — the standard pattern behind most production web applications on AWS, built to understand every layer rather than deploy from a template.

## Architecture

```mermaid
graph TB
    Internet((Internet))
    IGW[Internet Gateway]
    ALB[Application Load Balancer<br/>web-alb]

    subgraph VPC["VPC: my-first-vpc (10.0.0.0/16)"]
        subgraph AZ1["Availability Zone A"]
            PubA[Public Subnet A]
            PrivA[Private Subnet A]
        end
        subgraph AZ2["Availability Zone B"]
            PubB[Public Subnet B]
            PrivB[Private Subnet B]
        end
        ASG[Auto Scaling Group<br/>web-asg<br/>min 2 / max 4]
        EC2A[EC2 Instance<br/>Amazon Linux 2023]
        EC2B[EC2 Instance<br/>Amazon Linux 2023]
    end

    Internet --> IGW --> ALB
    ALB --> PubA
    ALB --> PubB
    PubA --> EC2A
    PubB --> EC2B
    ASG -.manages.-> EC2A
    ASG -.manages.-> EC2B
```

## What it does

An Application Load Balancer accepts HTTP traffic from the internet and distributes it across two EC2 instances running in separate Availability Zones, inside a custom VPC I designed from scratch (not the default one). An Auto Scaling Group keeps exactly the right number of healthy instances running at all times, replacing any that fail health checks automatically.

## Design decisions

**Custom VPC over default VPC.** Built a VPC with 10.0.0.0/16 CIDR, spanning 2 Availability Zones, each with a public and private subnet pair — 4 subnets total. Public subnets route to an Internet Gateway; private subnets don't, by design, so anything placed there (a database, an internal service) is unreachable from the internet regardless of its security group. The only thing distinguishing "public" from "private" is a single routing table entry — there's no other magic to it.

**Systems Manager Session Manager over SSH.** Every EC2 instance is managed without an open port 22, using an IAM role (with the `AmazonSSMManagedInstanceCore` policy) that lets Session Manager connect via outbound HTTPS instead of inbound SSH. This removes an entire class of exposure (brute-force SSH attempts, key management, IP-allowlisting headaches) that a typical SSH-based setup carries.

**Launch Template + Auto Scaling Group over manually managing instances.** Instance configuration (AMI, instance type, security group, IAM role, startup script) lives in a reusable Launch Template. The Auto Scaling Group references it, so replacing a failed instance means launching an identical one automatically — no manual reprovisioning.

## Problems hit and fixed

**Auto Scaling Group launched into the wrong subnets.** After wiring up the ALB and target group, target health checks failed with Bad Gateway errors. Root cause: the ASG's subnet configuration pointed at the private subnets instead of the public ones — instances had no internet route, so the startup script's `yum install httpd` silently failed and the web server never started. Fixed by correcting the ASG's subnet selection and running an Instance Refresh to replace the broken instances.

**Launch Template overriding Auto-assign Public IP.** Even after fixing the subnet, new instances still had no public IP — the Launch Template's network interface setting explicitly disabled it, overriding the subnet-level default. Fixed by creating a new Launch Template version with Auto-assign Public IP set to Enable.

**EC2 Instance Connect (browser SSH) intermittently failing.** Before switching this project to Session Manager, direct SSH kept failing with a connection error even after re-detecting the correct source IP for the security group rule — traced to the local network's outbound IP not reliably matching what AWS detected. This is what motivated the move to Session Manager as the permanent fix rather than continuing to fight IP-based security group rules.

## Verification

Confirmed load balancing was actually working (not just configured) by repeatedly requesting the ALB's DNS name and observing the response alternate between two different instance hostnames — proof that traffic was genuinely being distributed across both Availability Zones, not just hitting one instance.

## Cost note

An Application Load Balancer is not covered by AWS Free Tier (unlike EC2, which is). Ran this exercise briefly, confirmed it worked, then deleted the ALB, Target Group, and Auto Scaling Group to keep the real cost under $1.
