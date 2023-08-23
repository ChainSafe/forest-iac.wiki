## Forest IAC Services Bi-weekly Maintenance Guide

###  Purpose of the Guide

This Bi-weekly Maintenance Guide specifically targets the routine upkeep of `forest-mainnet`, `forest-calibnet`, `lotus-mainnet`, `Daily-Snapshot`, and `Sync-check`. Through clear and concise steps, our aim is to ensure the reliability, security, and peak performance of these services.

#### Why Bi-weekly Maintenance?

A bi-weekly maintenance schedule ensures that our services are routinely checked, updated, and assessed for any anomalies. This frequency not only keeps our services up-to-date but also allows us to promptly detect and rectify any issues, reducing the chances of prolonged disruptions.



With this vision in mind, let's delve into the core maintenance procedures:

#### Basic Pre-checks:

- Verify the status of all nodes to confirm they are operational. You can conveniently assess this by reviewing the [New Relic Dashboard](https://onenr.io/0VjYxXbJER0) for all active nodes. Additionally, log into [Digital Ocean](https://cloud.digitalocean.com/projects) for further confirmation. Document any inconsistencies or anomalies you observe or open and issue [here](https://github.com/ChainSafe/forest-iac/issues/new/choose)

- Check The snapshot buckets for [Mainnet](https://cloud.digitalocean.com/spaces/forest-snapshots/mainnet) and [Calibnet](https://cloud.digitalocean.com/spaces/forest-snapshots/calibnet). Ensure that the snapshots are being updated consistently and on schedule.

#### Filecoin Node Health and Synchronization:

For insight to how the filecoin nodes are running the follow following steps below.

#### Check the New Relic [Forest-mainnet](https://onenr.io/0MRNK9py7jn) and [Forest-calibnet](https://onenr.io/0ERPNlMG2QW) dashboard. they should provide with overall health of the nodes.

#### Examine the logs for [forest-mainnet](https://onenr.io/0MR2b1ynpRY), [forest-calibnet](https://onenr.io/0qwLe4vJrR5) and [lotus-mainnet](https://onenr.io/0BQr0pxnpRZ) logs. Note any discrepancies or unusual patterns, and report issues[here](https://github.com/ChainSafe/forest-iac/issues/new/choose)

#### For lotus-mainnet node you might need to login into the node to gain more insight and Confirm synchronization status with the wider network.

- Begin by logging into the node.
- Once inside, execute the following command to enter the running container:

```bash
docker exec -it lotus-mainnet bash
```
- To verify the synchronization status, use:

```bash
lotus sync status
```

- For a overview of the lotus node, run:

```bash
lotus info
```

### Service Health Checks 

#### Daily-Snapshot:

- Verify that the snapshot generation process is free of errors.
- Inspect the latest snapshots for data consistency and completeness.
- Ensure there's sufficient storage space for upcoming snapshots.

#### Sync-check:

- Execute the synchronization check script/tool.
- Confirm synchronization status and document any discrepancies.

### Post-maintenance Review:

- Check the overall health metrics and performance indicators of each node and service.
- Confirm that all services are running, accessible, and responsive.
- Document any anomalies or discrepancies observed during the maintenance. Open any required issues on the GitHub repository.

### Feedback and Improvements:

- Spend a few moments reflecting on the maintenance process. Were there areas that took longer than expected? Were there challenges faced?
- Consider ways in which the maintenance process can be further optimized or automated.
- Update this guide periodically to reflect changes, improvements, or new steps.
