# CFE - Traffic is not processed by Active VE after step 1 or step 3

## Problem

The deployment templates typically associate any `forwarding-rule`s , `Alias IPs`,
and `routes` managed by the template to a hard-coded instance in the group. When
the GDM or Terraform update is applied, these resources may be **reassigned** to
replicate the hard-coded expectation, which may not match the active instance.

For example, if I have an existing deployment where the current active VE is `bigip2`:

![bigip2 active](images/cfe_no_traffic/initial_bigip2_active.png)

After applying step 1 changes, the `forwarding-rule` has been reset to send traffic
to `bigip1`, just like it was when I initially deployed it. The problem is that
CFE is only triggered when BIG-IP active/standby state changes, which has not happened.

![active mismatch](images/cfe_no_traffic/mismatch.png)

* GCP is sending traffic to `bigip1` (standby) because that is what the template
  instructed
* BIG-IP failover group still has `bigip1` as standby, because there have been no
  failover events to change this status

## Solutions

### Trigger a failover

The simplest and most expedient solution is to trigger a failover event by forcing
`bigip2` to standby; this will promote `bigip1` to active and trigger CFE which
can reset all `routes`, `forwarding-rules`, and `alias IPs` accordingly.

![force to standby](images/cfe_no_traffic/force_failover_to_bigip1.png)

### Trigger CFE endpoint on `bigip2`

As per [CFE troubleshooting documentation](https://clouddocs.f5.com/products/extensions/f5-cloud-failover/latest/userguide/troubleshooting.html#failover-objects-are-not-mapped-to-the-active-big-ip-after-a-cluster-reboot),
"you can force a failover event by POSTing to the
[/trigger](https://clouddocs.f5.com/products/extensions/f5-cloud-failover/latest/userguide/apidocs.html#tag/Trigger)
endpoint of the currently active BIG-IP".

Send a POST request to https://bigip2-mgmt-address/mgmt/shared/cloud-failover/trigger
with body content

```json
{"action":"execute"}
```

![trigger cfe](images/cfe_no_traffic/trigger_cfe.png)

This will cause CFE to reset all GCP resources it knows of to match `bigip2`.
