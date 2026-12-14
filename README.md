# Study Notes of AWS EC2,S3 and RDS

*Business problem:*
-How does these 3 services works when there's a huge spike of traffic when launching a big promo on the website?

<img width="1266" height="835" alt="image" src="https://github.com/user-attachments/assets/b2f1df88-72df-4b4e-8297-3c9e47d0d68a" />

**Here's how to read it:**

-Users hit the load balancer for app requests, and fetch images and videos straight from S3 (usually through a CDN), so your servers don't carry that load.

-The load balancer only sends traffic to healthy EC2 servers.

-Two availability zones mean one data center failing doesn't take you down.

-The Auto Scaling group adds or removes EC2 servers as traffic changes.

-S3 and the database sit outside the servers, so a crashed EC2 can be replaced without losing anything.
