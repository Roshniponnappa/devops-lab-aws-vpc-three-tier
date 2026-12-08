The VPC range: a /16 from private space. Choose one that does not collide with a network you might peer with later (the staging VPCs of the other labs use 10.1.0.0/16 and 10.2.0.0/16)

10.3.0.0/16

Six subnets, two per tier, in two availability zones, each /24. Name them web-a, web-b, app-a, app-b, data-a, data-b, and tag each with Tier = web, Tier = app or Tier = data

(web) web-a AZ-1 -10.3.1.0/24
(web) web-b AZ-2 -10.3.2.0/24
(app) app-a AZ-1 -10.3.11.0/24
(app) app-b AZ-2 -10.3.12.0/24
(data) data-a AZ-1-10.3.21.0/24
(data) data-b AZ-2-10.3.22.0/24

Which subnets are public. How many usable addresses does AWS give you in a /24? (It is not 256.)

(web) need to be public 
(app) private
(data) need to be private
256 -5 (AWS resources)-251 Useable resources