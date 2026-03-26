FOLLOWED STAR METHOD DO MAKE THE DOCUMENTATION

Situation
•	Tyrell Crop, a global client, needed a highly secure, geo redundant application architecture.
•	Their application served two types of content:
o	Static images (/images/*)
o	Dynamically rendered webpages (/*)
•	The challenge: ensure global availability, low latency, and strict security, with path-based routing to separate image traffic from dynamic content.
•	As a consultant from Fortray Global Services, I was responsible for designing and implementing this solution.

Task

•	Build a globally distributed, secure load balancing architecture on Azure.
•	Ensure:
o	Latency-based routing so users connect to the nearest region.
o	Path-based routing so /images/* requests are served from a dedicated pool of VMs.
o	High availability with redundancy across multiple regions.
o	Security hardening with WAF policies and controlled access.
•	Document the deployment workflow for reproducibility, validation, and teardown

Action

I approached the solution methodically:
1.	Global Routing Setup
o	Created an Azure Traffic Manager profile with latency-based routing.
o	Configured endpoints for regional Application Gateways (East US + secondary region).
2.	Regional Networking & Security
o	Provisioned VNets with subnets (AppGwSubnet, BackendSubnet).
o	Applied NSGs to restrict inbound traffic (only HTTPS from AppGw).
o	Disabled public RDP; used Azure Bastion/JIT for secure management.
3.	Application Gateway with WAF
o	Deployed App Gateway v2 (WAF enabled).
o	Configured HTTPS listener with TLS certificates.
o	Implemented path-based routing rules:
	/images/* → Image VM pool
	/* → Dynamic App VM pool
o	Created custom health probes for each pool (/images/health.html, /health.html).
4.	Compute Layer
o	Provisioned VM Scale Sets (preferred over Availability Sets) for scalability.
o	Installed web servers: image pool served static content, app pool served dynamic pages.
o	Configured autoscaling policies based on CPU/load metrics.
5.	Validation & Documentation
•	Tested latency routing by simulating requests from different geographies.
•	Validated path-based routing by accessing /images/* vs /.
•	Conducted failover tests: disabling East US endpoint to confirm Traffic Manager rerouted traffic.
•	Documented deployment, validation, and teardown steps for reproducibility.

Result

•	Delivered a secure, globally distributed architecture that met Tyrell Crop’s requirements.
•	Achieved:
o	Low latency access for global users via Traffic Manager.
o	Path-based routing ensuring separation of image and dynamic workloads.
o	High availability with regional redundancy.
o	Enhanced security through WAF, NSGs, and TLS.
•	The client was able to scale confidently and maintain operational resilience.
•	My structured documentation allowed future deployments to be replicated easily, strengthening Fortray Global Services’ reputation for operational excellence.
•	Achieved:
o	Low latency access for global users via Traffic Manager.
o	Path-based routing ensuring separation of image and dynamic workloads.
o	High availability with regional redundancy.
o	Enhanced security through WAF, NSGs, and TLS.
•	The client was able to scale confidently and maintain operational resilience.
