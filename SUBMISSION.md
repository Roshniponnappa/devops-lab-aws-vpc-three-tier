# Submission

Fork URL: https://github.com/Roshniponnappa/devops-lab-aws-vpc-three-tier

## Files to commit

- [ ] `notes.md` with your CIDR plan and the commands you used (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?

**Your answer:**
“VpcId”: “vpc-09a1531cdb282f478",
            “OwnerId”: “686699774218"
        },
        {
            “Associations”: [
                {
                    “Main”: false,
                    “RouteTableAssociationId”: “rtbassoc-0ba25774168008384",
                    “RouteTableId”: “rtb-06b194a5e152763a1",
                    “SubnetId”: “subnet-0c0f125e8f2549c8d”,
                    “AssociationState”: {
                        “State”: “associated”
                    }
                },
                {
                    “Main”: false,
                    “RouteTableAssociationId”: “rtbassoc-028a633c08718cc25",
                    “RouteTableId”: “rtb-06b194a5e152763a1",
                    “SubnetId”: “subnet-00d441d4438becdc8",
                    “AssociationState”: {
                        “State”: “associated”
                    }
                }
            ],
            “PropagatingVgws”: [],
            “RouteTableId”: “rtb-06b194a5e152763a1",
            “Routes”: [
                {
                    “DestinationCidrBlock”: “10.3.0.0/16”,
                    “GatewayId”: “local”,
                    “Origin”: “CreateRouteTable”,
                    “State”: “active”
                },
                {
                    “DestinationCidrBlock”: “0.0.0.0/0”,
                    “NatGatewayId”: “nat-0af53dcebb690e400”,
                    “Origin”: “CreateRoute”,
                    “State”: “active”
                }
            ],
            “Tags”: [
                {
                    “Key”: “Name”,
                    “Value”: “app-roshni-route-table”
                },
                {
                    “Key”: “student”,
                    “Value”: “roshni”
                },
                {
                    “Key”: “lab”,
                    “Value”: “aws-vpc-three-tier”
                }
            ],
            “VpcId”: “vpc-02a228646e9672982",
            “OwnerId”: “686699774218"
        },
        {
            “Associations”: [
                {
                    “Main”: false,
                    “RouteTableAssociationId”: “rtbassoc-04701d8e5abfa75a8",
                    “RouteTableId”: “rtb-0b009cd1a0fcad494",
                    “SubnetId”: “subnet-0733f330d1ba64c79",
                    “AssociationState”: {
                        “State”: “associated”
                    }
                }
            ],
            “PropagatingVgws”: [],
            “RouteTableId”: “rtb-0b009cd1a0fcad494",
            “Routes”: [
                {
                    “DestinationCidrBlock”: “10.3.0.0/16”,
                    “GatewayId”: “local”,
                    “Origin”: “CreateRouteTable”,
                    “State”: “active”
                },
                {
                    “DestinationCidrBlock”: “0.0.0.0/0”,
                    “GatewayId”: “igw-05cec19bf379754a2”,
                    “Origin”: “CreateRoute”,
                    “State”: “active”
                }
            ],
            “Tags”: [
                {
                    “Key”: “Name”,
                    “Value”: “web-roshni-route-table”
                },
                {
                    “Key”: “lab”,
                    “Value”: “aws-vpc-three-tier”
                },
                {
                    “Key”: “student”,
                    “Value”: “roshni”
                }
            ],
            “VpcId”: “vpc-02a228646e9672982",
            “OwnerId”: “686699774218"
        }
    ]

Web tier had internet gateway
App tier had NAT gateway
Data tier had neither( it cannot to internet)


### Q2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?

clippy-data for both security group and network ACL(Stateless).The custom ACl protects entire subnet.It doesnt automatically return the traffic.



### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

PASS  no AWS keys in the repository
Your handle: roshni (the checks look only at resources tagged student=roshni)
== The VPC and its six subnets ==
PASS  exactly one VPC tagged lab=aws-vpc-three-tier and student=roshni, a /16 in private address space
PASS  six subnets, two per tier, tagged Tier = web, app, data
PASS  each tier spans two different availability zones
PASS  subnets are /24 to /26, inside the VPC and do not overlap
PASS  only the web subnets give servers a public IP automatically
== Routes: who can reach the internet ==
PASS  web subnets: 0.0.0.0/0 goes to an internet gateway
PASS  app subnets: 0.0.0.0/0 goes to a NAT Gateway (out, not in)
PASS  data subnets: NO default route at all (no internet gateway, no NAT: not in either direction)
PASS  a NAT Gateway is available and sits in a WEB (public) subnet
PASS  the NAT Gateway and its Elastic IP are tagged student=roshni (the teardown finds them by that tag)
PASS  an internet gateway is attached
== Security groups: each tier trusts only the one in front of it ==
PASS  security groups clippy-web, clippy-app and clippy-data exist
PASS  clippy-web: 80 and 443 from anywhere, nothing else
PASS  clippy-app: port 8000 from the clippy-web group only
PASS  clippy-data: port 5432 from the clippy-app group only
== The network ACL on the data subnets (the second lock) ==
PASS  a custom network ACL is associated with BOTH data subnets
PASS  inbound: TCP 5432 allowed from each app subnet, nothing else allowed
PASS  outbound: the replies (ephemeral ports 1024-65535) allowed to the app subnets only
PASS  no rule allows 0.0.0.0/0 on that ACL
ALL CHECKS PASSED (20/20)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle roshni
PASS  no VPC tagged student=roshni
PASS  no NAT Gateway tagged student=roshni (it bills every hour)
PASS  no Elastic IP tagged student=roshni
PASS  no internet gateway, subnet or security group tagged student=roshni

TEARDOWN VERIFIED (4/4) in account 686699774218
