## Third-Party Monitoring Evaluation

This document has an important goal: 
* To have an understanding of the desired state for the Forest Infrastructure monitoring set-up involving the use of managed monitoring platform and other additional services 

Managed Monitoring Services considered:
- New Relic 
- Datadog 
- Grafana Cloud 

## Monitoring Requirements For Each Service

### Snapshot-Service
The accepted criteria are as follows:
- External monitoring of the snapshot service, independent of the service's self-monitoring. 
- Checking whether the last snapshot is older than 30 hours and sending an alert via Slack. 
- Checking if any snapshot is smaller than a given size (GB) and sending an alert via Slack.
- Checking if full snapshots don't have a corresponding `SHA` sum file or if there is a stray `SHA` sum file and sending an alert via Slack.
- Checking if any snapshot doesn't match a name pattern and sending an alert via Slack.

Furthermore, the proposed solution is as follows:

- **Managed Monitoring Service (Initial Consideration):** Ideally, a managed monitoring platform would provide comprehensive and effective oversight of our Snapshot Service. Services such as New Relic, Datadog, and Grafana Cloud are under consideration. However, these platforms generally lack native support for Digital Ocean Spaces and are typically designed with AWS S3; notably, Digital Ocean Spaces are S3-compatible, which suggests the potential for compatibility. Therefore, we aim to explore potential workarounds, integrations, or compatibility options that enable these platforms to monitor our DigitalOcean Space effectively. However, we must acknowledge that the feasibility and effectiveness of this solution can only be fully assessed during the actual implementation process. This underscores the importance of flexibility and contingency planning in our monitoring strategy.

**- DigitalOcean (DO) Function:** If our chosen managed services cannot meet all requirements or are not cost-effective, we will consider developing a custom function in DO to handle these checks.

### Sync-Check Service
The accepted criteria are as follows:
- The service should always be running. 
- Send an alert via Slack when the service is down.

Furthermore, the proposed solution is as follows:

- **Managed Monitoring Service:** Most managed services can monitor whether a service is running and send alerts based on those metrics. Depending on the specifics of the Sync-Check Service, solutions like New Relic, Datadog, or Grafana Cloud are suitable. This will be confirmed during the implementation phase.

### Forest and lotus Nodes (Mainnet and Calibnet)
The accepted criteria are as follows:
- The nodes should always be running, and their epochs should be consistently advancing. If these conditions aren't met, an alert should be sent via Slack.
- The storage volume of the nodes should be manageable. If it is nearing capacity, an alert should be triggered via Slack. 
- Log aggregation set-up to analyze, query, and store Logs for long-term retention 

Furthermore, the proposed solution is as follows:

- **Managed Monitoring Service:** Managed services such as New Relic, Datadog, or Grafana Cloud can often monitor server nodes, including checking if the nodes are running, tracking specific metrics (like epoch advancement), and monitoring storage usage. These capabilities will need to be confirmed during the implementation phase.

## Conclusion 
The plans outlined in this document represent my initial strategy for effectively monitoring the Forest Infrastructure. However, these considerations are still being determined and will likely evolve. As we continue to work on and expand the infrastructure, new requirements and unexpected challenges may arise. Therefore, the big plan is to remain flexible, continuously re-evaluating and refining our approach. This iterative process ensures that the highest levels of reliability and performance are maintained within the Forest Infrastructure. 



## Evaluating Managed Monitoring Offers 

### New Relic
**New Relic Standard Plan**
- Cost: It varies depending on the usage 

The components include:
- 1 full platform user free after $99/month/user maximum of 5
- 100GB of data ingest per month for free, then 0.03 per GB after that 
- Basic users: unlimited
- Core user: $49/month per user 

**New Relic Pro Plan**
- Cost: It varies depending on the usage 

The components include:
- 1 full platform user free and then $349/month per user 
- 100GB of data ingest per month for free, then 0.03 per GB after that 
- Basic users: unlimited
- Core user: $49/ month per user 

**New Relic Enterprise Plan**
- Cost: It varies depending on the usage

The components include:
- 1 full platform user free and then $549/month per user
- 100GB of data ingest per month for free, then 0.03 per GB after that 
- Basic users: unlimited

**Features:**
- Core user: $49/ month per user

You can also get more details on the pricing page [here](https://newrelic.com/pricing#pricing_plan-data)


### Datadog 
**Pro Plan Pricing(On demand):**

- Infrastructure Monitoring: $18 per host/month. 
- APM: $35 per host/month. 
- Log Management: $0.10 per ingested GB/month. 
- Log Retention: $2.50 per million log events/month. 
- Log Forwarding to Custom Destinations: $0.25 per GB outbound/destination/month.

It is also good to note that pricing for users is not explicitly mentioned on their pricing page; it might be best to contact Datadog for exact pricing details regarding user licenses.

**Enterprise Plan Pricing(On-demand):**

- Infrastructure Monitoring: $27 per host/month. 
- APM: $40 per host/month. 
- Log Management: $0.10 per ingested GB/month. 
- Log Retention: $2.50 per million log events/month. 
- Log Forwarding to Custom Destinations: $0.25 per GB outbound/destination/month.

It is also good to note that pricing for users is not explicitly mentioned on their pricing page; it might be best to contact Datadog for exact pricing details regarding user licenses. You can also get more information about the pricing page [here](https://www.datadoghq.com/pricing/).


### Grafana Cloud Pricing
Grafana Cloud offers free, Pro, and Advanced plans. 

**Free Plan**
- Cost: Free. 
- Includes 10k metrics, 50GB logs, 14 days retention. 

**Pro Plan:**
- Cost: $49 per user/month. 
- Includes 15k metrics, 100GB logs, and 13 months of retention. 

**Advanced Plan:**
- Cost: Varies based on usage (contact Grafana for pricing). 
- Customizable metrics, logs, users, and retention period. 

Further details can be found on the [Grafana Cloud pricing page](https://grafana.com/pricing/).