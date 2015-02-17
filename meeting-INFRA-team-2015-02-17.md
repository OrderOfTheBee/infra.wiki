> We just had a board meeting with The Order Of The Bee, and overall we’re concerned about DISTRO and INFRA committees not really taking off, potentially blocking some of the cooler ideas.
> As I understand it we have the servers, and Heiko has made some very nice progress with them. Next step is to figure out how Martin’s puppet build can tie into all of this.
> I propose we set a meeting between all four of us to talk about where we are today, where we want to go and how to get there. 
> We also need to clearly define some concrete tasks and which skill sets they need so we can engage all the bees to wake them up. 

# Agenda
## 1. Status quo
Collect and describe what has been done so far
### Infrastructure server
Heiko
### Puppet builds
Martin
## 2. Requirements INFRA
What are the requirements and use cases the new infrastructure should solve?
### Bee core services
Network (firewall, reverse proxy, user management, VPN), mail, blog, website, demo, buildserver, internal documents & communication etc.
### Bee dev and testservers
VMs with defined OSes to be reset or cloned for development and test
### Bee distro service
VMs with services for automatic build, test, deployment (e.g. hudson)
VMs with defined client OSes for manual and automated testing (Different Windows Versions, Browsers, Office)
## 3. Compliance
The order of the bees is no official organisation which means OOTB can't be the owner of any assets (domain, servers, logo trademarks), rights (code) and goods. Servers, domains need to be orderd & paid by real persons or organisations. This means these real people and organisations registering or ordering these assets have all rights and duties. Besides the rights they will also be responsible for every kind of damage or breach of law. To minimize the risk of prosecution caused by activities from others, rules have to be applied and monitored. Also the law has to be identified which will apply (country of the registrant/owner/order party)
### Data Protection
document if and where personal data is stored, how is the data used and what is beeing done to protect this data
### Possible legal liabilities
### Remote access
* Who should get access in which role?
* Should access be monitored?
* Do we persist on real identities and how do we archive this?

### Transparency rules and approvals
Who will be responsible to grant access to resources, grant people to roles?
What are the rules and guidelines to grant anybody access or a role?
How to document who had access in which role in which timeframe and who applied that?
### How to process changes
Any change in the infrastructure should be documented anyhow to allow the team to support if something goes wrong. How to manage config changes in a pragmatic way?
## 4. Open issues
### configure mail in and out
* fix MX, PTR and SPF records
* Do we really need a split domain (different mx servers)? Are there any Cons for a single smart host?
Do prepare or decide anything we need to document the status quo first.

# Minutes