
# AWS Route 53 – Domain Name System (DNS)

## 1. What is DNS?

DNS stands for Domain Name System. It translates human-readable domain names into IP addresses that computers use to communicate.

For example:

- Domain: `www.example.com`
- IPv4 address: `203.0.113.10`

When a user enters a domain name in a browser, DNS helps the browser discover the destination IP address.

Without DNS, users would need to remember IP addresses instead of domain names.

### Basic DNS resolution flow

1. A user enters `www.example.com` in a browser.
2. The browser checks its DNS cache.
3. If no cached answer exists, the operating system or configured DNS resolver is queried.
4. A recursive resolver obtains the required DNS information, using cached results where available.
5. The resolver returns the IP address.
6. The browser connects to the destination server.

Simplified flow:

```text
User / Browser
      |
      v
DNS Resolver
      |
      v
DNS lookup
      |
      v
IP address returned
      |
      v
Browser connects to server
```

## 2. Important DNS Terminology

### Domain Name

A human-readable name used to access a website or service.

Example: `example.com`

### Subdomain

A domain that is part of another domain.

Examples:

- `www.example.com`
- `api.example.com`
- `mail.example.com`

### FQDN (Fully Qualified Domain Name)

The complete domain name identifying a particular host or service in the DNS hierarchy.

Example: `api.example.com`

### DNS Resolver

A DNS resolver receives DNS queries from clients and obtains the required DNS information.

It may return an answer from its cache or query other DNS servers.

### Authoritative Name Server

An authoritative name server holds the actual DNS records for a particular DNS zone and provides authoritative answers.

### TTL (Time To Live)

TTL specifies how long a DNS resolver can cache a DNS record before querying again.

For example:

```text
Record: www.example.com
Type: A
Value: 203.0.113.10
TTL: 300 seconds
```

The resolver can cache this answer for 300 seconds.

- Lower TTL: Changes can be noticed sooner, but DNS queries may increase.
- Higher TTL: More caching and fewer queries, but changes may take longer to become visible.

TTL does not guarantee that every client immediately refreshes its cached DNS answer when a record changes.

## 3. What is Amazon Route 53?

Amazon Route 53 is AWS's managed DNS service.

It provides:

- Domain registration.
- DNS hosting and management.
- DNS routing policies.
- Health checks.
- DNS failover.

It can route users to AWS resources such as:

- EC2 instances.
- Elastic Load Balancers.
- CloudFront distributions.
- S3 website endpoints.
- Other DNS destinations.

Route 53 is a globally available AWS service. It is not something that you deploy inside an EC2 instance or a particular VPC.

The name Route 53 refers to DNS, which traditionally uses port 53.

## 4. Hosted Zones

A hosted zone is a container for DNS records belonging to a domain or subdomain.

For example, a hosted zone for `example.com` can contain:

```text
example.com
www.example.com
api.example.com
mail.example.com
```

Route 53 supports two important types of hosted zones.

### A. Public Hosted Zone

A public hosted zone contains DNS records that are resolvable through the public DNS system.

Example:

```text
example.com
       |
       v
Public Hosted Zone
       |
       v
www.example.com
       |
       v
Public IP / Load Balancer
```

Use case:

A company hosts a public website and wants users on the internet to access it using its domain name.

### B. Private Hosted Zone

A private hosted zone contains DNS records that are resolvable only from associated VPCs through the applicable VPC DNS resolution path.

Example:

```text
Private VPC
     |
     v
Private Hosted Zone
     |
     v
db.internal.example.com
     |
     v
Private Database Address
```

Use case:

An application running inside a VPC needs to access a database using an internal DNS name.

Important points:

- A private hosted zone must be associated with one or more VPCs.
- The VPC DNS attributes `enableDnsSupport` and `enableDnsHostnames` must be enabled for private hosted zone use.
- Private hosted zones are not publicly resolvable through normal public DNS.

### Public vs Private Hosted Zone

| Feature | Public Hosted Zone | Private Hosted Zone |
|---|---|---|
| Accessibility | Public DNS | Associated VPCs |
| Main purpose | Public websites and services | Internal services |
| Example | `www.example.com` | `db.internal.example.com` |
| Internet users | Can resolve public records | Cannot normally resolve private records |

## 5. DNS Record Types

DNS records tell resolvers where a domain or service should point.

Important record types:

### A Record

Maps a domain name to an IPv4 address.

Example:

```text
Name: www.example.com
Type: A
Value: 203.0.113.10
```

### AAAA Record

Maps a domain name to an IPv6 address.

Example:

```text
Name: www.example.com
Type: AAAA
Value: 2001:db8::10
```

### CNAME Record

Maps one domain name to another domain name.

Example:

```text
Name: www.example.com
Type: CNAME
Value: example.net
```

The resolver must resolve the target name to obtain its final address.

Important restriction:

A CNAME cannot be created at the zone apex (the root of the hosted zone).

For example, a CNAME for `www.example.com` is allowed, but a CNAME for `example.com` is not.

### MX Record

Specifies the mail servers responsible for receiving email for a domain.

Example:

```text
Name: example.com
Type: MX
Value: 10 mail.example.com
```

The number represents the mail server priority. A lower number means higher priority.

### TXT Record

Stores text information associated with a domain.

Common uses:

- Domain ownership verification.
- SPF email authentication records.
- DKIM and other email security configurations.

Example:

```text
Name: example.com
Type: TXT
Value: "verification-token"
```

### NS Record

Identifies the authoritative name servers for a DNS zone.

When you create a Route 53 hosted zone, AWS creates NS records that identify the name servers assigned to that zone.

### SOA Record

Start of Authority record. It contains administrative information about the DNS zone, including information about the primary name server and zone refresh parameters.

### Quick Comparison

| Record | Purpose |
|---|---|
| A | Domain to IPv4 |
| AAAA | Domain to IPv6 |
| CNAME | Domain to another domain |
| MX | Mail server |
| TXT | Text and verification information |
| NS | Authoritative name servers |
| SOA | DNS zone administrative information |

## 6. Alias Records vs CNAME Records

This is an important Route 53 interview topic.

An Alias record is an AWS-specific DNS feature that can route a domain to supported AWS resources, such as:

- Elastic Load Balancers.
- CloudFront distributions.
- S3 website endpoints.
- Other supported AWS resources.

Example:

```text
example.com
     |
     v
Route 53 Alias Record
     |
     v
Application Load Balancer
     |
     v
Application Servers
```

### Differences

| Feature | Alias | CNAME |
|---|---|---|
| AWS-specific | Yes | No |
| Points to AWS resources | Supported targets | DNS names |
| Zone apex support | Yes, for supported targets | No |
| DNS record type | Usually A or AAAA | CNAME |
| TTL | Determined by target for AWS resource aliases | Configurable |
| Route 53 alias query charge | No charge for alias queries to AWS resources | Normal query charges apply |

Example:

Suppose a company wants:

```text
example.com
```

to point to an Application Load Balancer.

A CNAME cannot be created at the zone apex. An Alias A record can point to the load balancer.

For an AWS resource alias, Route 53 automatically tracks the resource's current addresses.

## 7. Route 53 Routing Policies

A routing policy determines how Route 53 responds to DNS queries.

Different policies solve different traffic-routing requirements.

### A. Simple Routing

Routes traffic to a single resource or a simple set of values.

Use case:

A small website hosted on one endpoint.

Example:

```text
www.example.com
       |
       v
203.0.113.10
```

### B. Weighted Routing

Distributes DNS responses between multiple resources according to assigned weights.

Use case:

A company wants to gradually move traffic from an old application to a new version.

Example:

| Resource | Weight |
|---|---:|
| Old application | 80 |
| New application | 20 |

Route 53 uses these weights to select DNS answers in the configured proportions.

Important: This is DNS response weighting, not an exact guarantee that 80% of HTTP requests will reach one server. Resolver caching can affect actual traffic distribution.

### C. Latency-Based Routing

Routes users to the AWS Region that provides the lowest measured network latency for the DNS query.

Use case:

A company has application deployments in multiple AWS Regions and wants users to reach a lower-latency endpoint.

Example:

```text
             Route 53
                 |
          +------+------+
          |             |
          v             v
      Mumbai         Singapore
      Region          Region
```

Route 53 selects the endpoint based on latency information.

### D. Failover Routing

Used for active-passive disaster recovery.

Example:

```text
           Route 53
               |
        Primary Endpoint
               |
        Health Check
               |
        If unhealthy
               |
               v
        Secondary Endpoint
```

If the primary endpoint is unhealthy, Route 53 can return the secondary endpoint for DNS queries.

Use case:

A company hosts its primary website in one Region and maintains a backup in another Region.

### E. Geolocation Routing

Routes DNS queries based on the geographic location of users.

Use case:

A company wants users in India to receive one application endpoint and users in Europe to receive another.

Example:

```text
             Route 53
                 |
          +------+------+
          |             |
          v             v
        India         Europe
       Endpoint       Endpoint
```

You can configure a default record for locations that do not match a specific geographic rule.

### F. Geoproximity Routing

Routes traffic based on the geographic location of users and resources.

You can also use a value called bias to expand or shrink the geographic area from which traffic is routed to a resource.

Use case:

A company wants to shift more users toward one regional deployment without changing the physical location of its infrastructure.

### G. Multivalue Answer Routing

Returns multiple healthy resource values in response to DNS queries.

Route 53 can return up to eight healthy records.

Use case:

A company has multiple web servers and wants DNS responses to contain multiple healthy server addresses.

Important: This is not a replacement for an application load balancer.

### Routing Policy Summary

| Policy | Main Purpose |
|---|---|
| Simple | Single resource or simple DNS response |
| Weighted | Distribute responses according to weights |
| Latency | Route based on network latency |
| Failover | Primary and secondary endpoints |
| Geolocation | Route based on user location |
| Geoproximity | Route based on user/resource location and bias |
| Multivalue | Return multiple healthy values |

## 8. Route 53 Health Checks

A health check monitors the health of an endpoint or another supported health-check target.

Route 53 can monitor:

- A web server.
- An application endpoint.
- Other health checks.
- A CloudWatch alarm.

For example:

```text
Route 53 Health Check
         |
         v
https://example.com/health
         |
         v
Endpoint responds successfully?
         |
     +---+---+
     |       |
    Yes      No
     |       |
  Healthy  Unhealthy
```

Health checks can be associated with DNS records to influence which records Route 53 returns.

### Example: Primary and Secondary Failover

Suppose:

- Primary application is hosted in Mumbai.
- Secondary application is hosted in Singapore.

Configuration:

1. Create a health check for the primary endpoint.
2. Create a primary failover record.
3. Create a secondary failover record.
4. Associate the appropriate health-check configuration.
5. Route 53 uses the primary while it is considered healthy and can return the secondary when the primary is unhealthy.

Important distinctions:

- A health check detects the configured endpoint's health.
- A failover routing policy determines which DNS record is returned.
- DNS caching means clients may continue using an older DNS answer until their cached entry expires.
- DNS failover does not automatically replicate application data or synchronize databases between Regions.

For supported AWS alias targets, Evaluate Target Health can be used to evaluate the health of the target resource.

## 9. Domain Registration vs DNS Hosting

These are two different responsibilities.

### Domain Registration

Domain registration means acquiring the right to use a domain name.

Example:

```text
example.com
```

A domain registrar manages the registration and renewal of the domain.

### DNS Hosting

DNS hosting means managing the DNS records that determine where domain names resolve.

Example:

```text
www.example.com -> Application Load Balancer
mail.example.com -> Mail Server
```

Route 53 can provide both domain registration and DNS hosting.

However, you do not have to register a domain through Route 53 to use its DNS hosting.

You can register a domain with another registrar and use Route 53 as its DNS provider by updating the domain's authoritative name server delegation.

## 10. Name Server Delegation

When a public hosted zone is created in Route 53, AWS assigns four authoritative name servers and creates NS records for the zone.

For Route 53 to become authoritative for an existing domain, the domain's registrar must be configured with the Route 53 name servers.

Simplified process:

1. Register or already own a domain.
2. Create a public hosted zone in Route 53.
3. Route 53 assigns name servers.
4. Copy the assigned name servers.
5. Update the domain's name server delegation at the registrar.
6. Create the required DNS records.
7. Verify DNS resolution.

Important:

Creating a hosted zone alone does not automatically make Route 53 authoritative for a domain registered elsewhere.

The registrar's name server delegation must point to the correct Route 53 name servers.

## 11. Route 53 Resolver

Route 53 Resolver provides DNS resolution for resources in VPCs and supports hybrid DNS architectures.

Important concepts:

### Inbound Resolver Endpoint

Allows DNS queries from an on-premises network to be forwarded into a VPC for resolution using AWS DNS resolution.

Example:

An office network needs to resolve private DNS names hosted in a Route 53 private hosted zone.

### Outbound Resolver Endpoint

Allows DNS queries originating in a VPC to be forwarded to DNS servers outside AWS, such as on-premises DNS servers.

Example:

An EC2 instance needs to resolve an internal company domain maintained by an on-premises DNS server.

### Resolver Rules

Resolver rules determine which DNS queries should be forwarded to specified DNS servers.

These features are useful when a company operates both AWS infrastructure and its own data center.

Note: Resolver endpoints and related configurations can incur charges.

## 12. Practical DNS Commands

You can learn and test basic DNS resolution from your Ubuntu machine without creating AWS resources.

### Install DNS utilities

```bash
sudo apt update
sudo apt install dnsutils -y
```

This provides tools such as `dig` and `nslookup`.

### Use nslookup

```bash
nslookup example.com
```

Displays the DNS answer returned by the configured resolver.

### Use dig

```bash
dig example.com
```

Displays DNS query details, including the answer section and query time.

### Query a specific record type

A record:

```bash
dig example.com A
```

AAAA record:

```bash
dig example.com AAAA
```

MX record:

```bash
dig example.com MX
```

NS record:

```bash
dig example.com NS
```

TXT record:

```bash
dig example.com TXT
```

### Check a particular DNS server

```bash
dig @8.8.8.8 example.com
```

This sends the DNS query to Google's public DNS resolver.

### Check the DNS response TTL

```bash
dig example.com
```

Look at the ANSWER SECTION. The number after the record name and class indicates the remaining TTL in seconds for the returned cached answer, where applicable.

### Check DNS delegation

```bash
dig example.com NS
```

This helps identify the name servers associated with the domain.

## 13. Real-World Troubleshooting Scenarios

### Scenario 1: Website works using an IP address but not using its domain name.

Possible causes:

- Incorrect DNS record.
- Incorrect IP address in the A record.
- DNS delegation points to the wrong name servers.
- DNS cache contains an old answer.
- Domain registration or DNS configuration issue.

Investigation:

```bash
dig example.com
dig example.com NS
nslookup example.com
```

Compare the returned records with the intended DNS configuration.

### Scenario 2: You changed a DNS record, but users still reach the old server.

Possible cause:

DNS caching.

Resolvers may still have the old answer cached until its TTL expires.

I would:

1. Check the record's configured TTL.
2. Check the response using `dig`.
3. Query multiple resolvers if needed.
4. Wait for cached answers to expire.
5. Confirm the new answer is being returned.

### Scenario 3: A company wants to send a small percentage of traffic to a new application version.

I would use Weighted Routing.

For example:

- Old application: weight 90.
- New application: weight 10.

This allows gradual DNS-based traffic distribution.

I would monitor the new application and adjust the weights as needed.

Remember that DNS caching means actual request percentages may differ from the configured weights.

### Scenario 4: A company needs disaster recovery across two AWS Regions.

I would configure:

1. A primary application endpoint.
2. A secondary application endpoint.
3. Route 53 health checks or target health evaluation.
4. Primary and secondary failover records.
5. Appropriate data replication and application recovery processes.

If the primary becomes unhealthy, Route 53 can return the secondary endpoint.

DNS failover alone does not guarantee application recovery. The secondary environment must be operational and contain the required application data.

### Scenario 5: Internal application services need private DNS names.

I would create a Route 53 private hosted zone and associate it with the required VPCs.

For example:

```text
api.internal.example.com
db.internal.example.com
```

The application can use these internal names instead of hardcoding private IP addresses.

### Scenario 6: Users in different countries should reach different application endpoints.

I would use Geolocation Routing.

For example:

- India users -> India endpoint.
- European users -> Europe endpoint.
- Default record -> fallback endpoint.

If the requirement is to choose the Region based on network latency rather than geographic location, I would consider Latency-Based Routing instead.

## 14. Important Best Practices

- Use Alias records when routing the zone apex to supported AWS resources.
- Choose TTL values according to how quickly DNS changes must take effect.
- Use health checks where DNS failover is required.
- Use private hosted zones for internal DNS names.
- Keep DNS records accurate and remove obsolete records.
- Verify name server delegation when migrating DNS providers.
- Monitor domain registration and renewal dates.
- Use appropriate access control for DNS administration.
- Do not rely on DNS failover as a replacement for application-level health monitoring, data replication, or disaster recovery.
- Remember that DNS routing is affected by caching.

## 15. Cost Considerations

Route 53 is not entirely free.

Potential charges include:

- Hosted zones.
- DNS queries.
- Health checks.
- Domain registration and renewal.
- Resolver endpoints and certain Resolver features.

For learning, use local DNS commands such as `dig` and `nslookup` first.

Do not create a hosted zone, register a domain, or configure Resolver endpoints just for practice without checking current pricing.

Official pricing:
https://aws.amazon.com/route53/pricing/

## 16. Official Documentation and Learning Resources

- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Route 53 Concepts](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html)
- [Supported DNS Record Types](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
- [Choosing Between Alias and CNAME](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [Choosing a Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Route 53 Health Checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [Private Hosted Zone Considerations](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-considerations.html)
- [Route 53 Pricing](https://aws.amazon.com/route53/pricing/)

## 17. Interview Questions

### 1. What is Amazon Route 53, and what is it used for?

Amazon Route 53 is AWS's managed DNS service. It provides DNS hosting, domain registration, health checks, and traffic-routing policies.

It can route users to resources such as EC2 instances, load balancers, CloudFront distributions, and S3 website endpoints.

### 2. What happens when a user enters a domain name in a browser?

The browser first checks its local DNS cache. If there is no usable cached answer, the operating system's configured resolver is queried.

A recursive resolver obtains the required DNS information, potentially querying DNS hierarchy servers if the answer is not cached.

It returns the IP address to the client, and the browser connects to the destination server.

### 3. What is the difference between a public and private hosted zone?

A public hosted zone contains DNS records that can be resolved through public DNS.

A private hosted zone contains DNS records intended for resolution from associated VPCs through AWS's private DNS resolution path.

I would use public hosted zones for websites and private hosted zones for internal application services.

### 4. What is the difference between an A record and a CNAME record?

An A record maps a domain name directly to an IPv4 address.

A CNAME record maps one domain name to another domain name.

For example, an A record can map `www.example.com` to `203.0.113.10`, whereas a CNAME can map `www.example.com` to `example.net`.

### 5. Why can't we create a CNAME record at the root domain?

DNS does not allow a CNAME at the zone apex because the apex must also contain other required DNS records, such as NS and SOA records.

In Route 53, I can use an Alias A or AAAA record to point the root domain to supported AWS resources, such as an Application Load Balancer.

### 6. What is the difference between Alias and CNAME records in Route 53?

An Alias is a Route 53-specific feature that can point to supported AWS resources and can be used at the zone apex.

A CNAME is a standard DNS record that points one domain name to another domain name, but it cannot be used at the zone apex.

For an AWS load balancer, I would generally use an Alias record.

### 7. What is TTL, and how does it affect DNS changes?

TTL specifies how long a DNS resolver can cache a DNS record.

A lower TTL allows resolvers to query for updated answers sooner, but can increase DNS query volume.

A higher TTL reduces repeated DNS queries but can delay the visibility of DNS changes.

### 8. A company wants to distribute traffic between two application versions in a 90:10 ratio. Which routing policy would you use?

I would use Weighted Routing.

I would create two records with the same name and type, assigning a weight of 90 to the existing application and 10 to the new application.

Route 53 uses these weights to select DNS answers.

However, actual HTTP request distribution may differ because DNS resolvers cache answers.

### 9. What is the difference between Latency Routing and Geolocation Routing?

Latency Routing chooses an endpoint based on the lowest measured network latency for the DNS query.

Geolocation Routing chooses an endpoint based on the geographic location of the user.

If the goal is better network response time, I would consider Latency Routing. If the goal is to serve different content or endpoints based on user location, I would consider Geolocation Routing.

### 10. How would you configure DNS failover if the primary application becomes unavailable?

I would configure primary and secondary endpoints, create the necessary health checks or target-health evaluation, and configure Failover Routing records.

When the primary is considered unhealthy, Route 53 can return the secondary endpoint.

I would also ensure that the secondary application and its data are ready to serve traffic.

### 11. Does Route 53 automatically move all users to the backup server immediately after a failure?

No. Route 53 can change the DNS answers it returns, but DNS resolvers and clients may still have the old answer cached.

The actual failover time depends on health-check detection, DNS TTL, resolver caching, and client behavior.

Existing connections are not automatically moved to another server.

### 12. What is a health check in Route 53?

A health check monitors a configured endpoint, another health check, or a CloudWatch alarm.

It can be associated with DNS routing records so Route 53 can avoid returning unhealthy endpoints in supported configurations.

### 13. What is the difference between domain registration and DNS hosting?

Domain registration is the process of registering and maintaining ownership of a domain name.

DNS hosting is the management of DNS records that determine where the domain resolves.

A domain can be registered with one provider while its DNS hosting is managed by Route 53.

### 14. What happens when you create a public hosted zone in Route 53?

Route 53 creates a hosted zone and assigns authoritative name servers.

It also creates NS and SOA records.

To make Route 53 authoritative for a domain registered elsewhere, I must update the domain's name server delegation at the registrar to use the assigned Route 53 name servers.

### 15. A company wants its EC2 instances to communicate using internal DNS names instead of private IP addresses. How would you implement this?

I would create a Route 53 private hosted zone, associate it with the required VPCs, and create records for the internal services.

For example, the application could connect to `db.internal.example.com` instead of using a hardcoded database IP address.

### 16. What is Route 53 Resolver, and when would you use inbound and outbound endpoints?

Route 53 Resolver handles DNS resolution for VPCs and supports hybrid DNS architectures.

An inbound endpoint allows on-premises DNS clients to send queries into AWS for private DNS resolution.

An outbound endpoint allows DNS queries from a VPC to be forwarded to external DNS servers, such as an on-premises DNS server.

### 17. You changed a DNS record, but users are still reaching the old server. How would you troubleshoot it?

I would check:

1. Whether the correct hosted zone was modified.
2. Whether the domain delegates to the correct name servers.
3. The record's current value and TTL.
4. Whether recursive resolvers are returning cached answers.
5. The answer from multiple DNS resolvers using `dig`.

I would allow the relevant cached entries to expire and verify the new DNS answer.

### 18. Can Route 53 replace an Application Load Balancer?

No. Route 53 provides DNS-based traffic direction. An Application Load Balancer operates at the application layer and distributes incoming requests across registered targets.

Route 53 can direct users to an Application Load Balancer, but it does not provide the same per-request load-balancing functionality.

### 19. What is the difference between Weighted Routing and Multivalue Answer Routing?

Weighted Routing selects DNS responses according to configured weights.

Multivalue Answer Routing can return multiple healthy resource values, up to eight, in a DNS response.

Neither should be treated as a full replacement for an application load balancer.

### 20. How would you migrate an existing domain's DNS hosting to Route 53?

I would:

1. Inventory all existing DNS records.
2. Create a Route 53 hosted zone.
3. Recreate the required DNS records.
4. Verify the records and values.
5. Obtain the four Route 53 name servers.
6. Update the registrar's name server delegation.
7. Verify DNS resolution from multiple resolvers.
8. Monitor the migration and retain the previous DNS configuration during the transition where possible.

I would plan the migration carefully to avoid interrupting website and email services.
