Nat Futterman
=============
(510) 225-5430 // nat.futterman@gmail.com
_________________________________________

OVERVIEW
--------

Site Reliability Engineer with 15 years of experience operating production infrastructure, from bare-metal datacenters to AWS. Broad background in incident response, capacity planning, infrastructure automation, storage, and database reliability. Experienced leading migrations and upgrades, improving operational practices such as blameless incident post-mortems, and working across engineering teams in 24/7 environments to improve infrastructure quality and reliability.


EXPERIENCE
----------

### Atlassian - Site Reliability Engineer, Databases // July 2024 - Nov. 2026

* Transitioned to a domain-aligned SRE team supporting Bitbucket and Confluence databases; became a database SME escalation point on-call for Jira, Confluence, and Bitbucket.
* Implemented DB connection and query outcome metrics in core Django application to create infrastructure SLOs for Bitbucket databases in parity with Confluence and Jira.
* Built internal automation around AWS Blue-Green Aurora upgrades to handle Bitbucket-specific requirements, reducing major-version upgrade disruptions from four hours to under 30 minutes.
* Managed AWS RDS and Aurora infrastructure across single- and multi-tenant deployments on two internal PaaS platforms.
* Automated developer and SRE database access and grants via AD groups and temporary passwords; led a query-optimization effort that enabled statement-timeout enforcement across the Bitbucket database fleet.
* Developed a knowledge-sharing program that trained database champions across Bitbucket engineering teams, helping bring database reliability and performance considerations into new code.

### Atlassian - Site Reliability Engineer, Bitbucket Cloud // June 2016 - June 2024

* Joined to maintain and expand primary and disaster-recovery datacenters, becoming a subject-matter expert on paired eight-node NetApp clusters of more than 2 PB each; owned capacity planning, compute growth, and major storage expansions, upgrades, and migrations.
* Led multiple aspects of a full datacenter move and build, including customer-data migration, while navigating pandemic-era procurement and coordination challenges; contributed to the move to a cloud solution the following year with minimal impact.
* Managed physical and cloud infrastructure configuration with Puppet and Terraform; troubleshot Python/Django application issues using SignalFx, New Relic, Splunk, and Sentry.
* Deployed containerized services on EC2 using an in-house orchestration platform and Bitbucket Pipelines, working within platform constraints to support shared RDS, Memcached, and SQS resources across application components.
* Managed AWS RDS and Aurora infrastructure, including complex clusters and major-version upgrades; took on DBA responsibilities spanning health monitoring, migrations, query reviews, incident response, and complex operational work.

### Opower - Systems Engineer // Apr. 2013 - May 2016

* Managed configuration for several hundred virtual and bare-metal servers with Puppet and some Chef; provisioned Scientific Linux and Ubuntu on Red Hat Virtualization, Proxmox, and bare metal.
* Planned and executed client-site migrations from legacy hardware to Nginx and HAProxy load balancers; migrated external DNS to DynECT and brought internal DNS into version control.
* Owned installation and setup of a five-rack expansion and a new disaster-recovery site, including network, SAN, and compute.
* Participated in a 24/7 on-call rotation as a first-line responder; troubleshot MySQL, RabbitMQ, and Jetty applications.
* Configured Arista switches and Palo Alto firewalls, and automated backups of network-device configurations.

### Box - Datacenter Technician // Oct. 2011 - Mar. 2013

* Provisioned CentOS and Scientific Linux servers from bare metal to production with Cobbler and Puppet, then helped migrate installation and DCIM workflows to Collins.
* Took on storage-administration responsibilities in close collaboration with Storage Operations across multi-petabyte infrastructure: performance testing, capacity planning, low-level RAID-controller work, and disk replacement. Built tools to track disk and volume health and forecast capacity needs.
* Troubleshot operating-system, hardware, and TCP/IP and physical-network issues across Dell and SuperMicro servers and Force10 and Cisco network equipment.
* Installed and maintained datacenter hardware, power, and networking across two sites during a period of rapid growth, and supported the initial buildout of a disaster-recovery site.


INDEPENDENT PROJECTS
--------------------

### Self-Hosted AI Platform // 2026

* Architected a three-host, on-premises AI platform: an Ubuntu compute node running a FluxCD-managed k3s cluster, a macOS Ollama inference host, and an OpenMediaVault server providing persistent NFS storage. Segmented lab, LLM, and home networks with VLANs and OPNsense firewall rules; configured Cilium CNI to advertise k3s service VIPs to OPNsense over eBGP.
* Deployed a local RAG stack on k3s using Open WebUI and SearXNG, and enabled secure remote access via Tailscale. Tuned inference, retrieval, and host OS settings to support distinct workflows and optimize performance within hardware constraints.


SKILLS
------

* **SRE and operations:** Production incident response, on-call operations, capacity planning, migrations, reliability and performance improvement, effective post-mortems, detailed and accurate documentation
* **Cloud and infrastructure as code:** AWS (EC2, RDS, Aurora, VPC, SQS), containerized infrastructure, CI/CD (Bitbucket Pipelines), Terraform, Puppet, Cobbler
* **Databases and storage:** PostgreSQL, MySQL, PgBouncer, query optimization, database migrations, NetApp SAN, NFS storage, hardware RAID
* **Observability and monitoring:**  CloudWatch, SignalFx, New Relic, Splunk, Sentry, Datadog
* **Networking and web servers:** DNS/BIND, VLANs, Direct Connect, Arista, Palo Alto; Envoy, HAProxy, Nginx, Gunicorn, Apache, Jetty
* **Languages and tools:** Python, Bash, some Go and Ruby; AI-assisted development, including writing detailed and accurate specifications and guiding coding agents
* **Personal project experience:** Kubernetes (k3s, FluxCD, Cilium); local LLM inference (Ollama); RAG (Open WebUI, SearXNG)


EDUCATION
---------

### University of California, Berkeley // Aug. 2005 - May 2009
B.A., Political Economy of Industrial Societies, with departmental honors. Concentration on information and communication technology in development; Honors thesis and conference publication on Uganda's village-phone program.


VOLUNTEER EXPERIENCE AND OTHER ACTIVITIES
-----------------------------------------

### Substitute Instructor, Aerial Silks and Lyra // Dec. 2024 - Present

* Teach classes of up to 12 adults, from beginners through strong intermediate students, with a focus on safety.

### Smoke & Mirrors Menagerie - Chief Engineer // Oct. 2020 - Present

* Assistant producer of a San Francisco-based circus and variety show.
* Produced videography and livestreams for all-virtual productions beginning in 2020; now responsible for promotional photo and video and live sound.

### University of California Marching Band // Aug. 2005 - May 2009

* Served as a marching instructor and computer committee member for three seasons.
