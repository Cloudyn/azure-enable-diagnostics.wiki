# Ensure your Azure VMs has monitoring diagnostics metrics enabled
## Why should you ensure that all your VMs have their monitoring diagnostics metrics enabled?
 
This helps you to:
* monitor the health of your VMs
* know when your VMs are reaching their memory, disk, CPU upper limits
* detect usage trends and anomalies
* set alert rules based on lower or upper thresholds
* control your costs by sizing according to required usage
* get cost effective sizing optimization recommendations from Cloudyn

Let's say you want to monitor the CPU % and Memory % of your Azure VMs.
These correspond to: "[Host] Percentage CPU" and "Memory percentage" / "Mem. percent available".

It should be easy within the Azure Portal to: 
create a graph containing these metrics for any of your Virtual machines, or
set Alert rules on these metrics
 
**_Unfortunately, it is common for some or all of these metrics not be unavailable, due to incorrect configuration._**

Try the following steps to determine the available metrics:
Under "Virtual machines", select a VM,  click Monitoring "Metrics". You should see a checkbox list including the above metrics.
Under "Virtual machines (classic)", select a VM, clicking "Overview", select the default graph containing "CPU Percentage". Clicking "Edit" should the above metrics

If you have VMs where these metrics are not available to be chosen, then follow the steps below.

## Automate enabling diagnostics on your VMs
To automate enabling diagnostics on your VM, you can use the utility available at https://github.com/Cloudyn/azure-enable-diagnostics

## Understanding the changes required
Enable these types of metrics requires the following steps:
Register "Microsoft.Insights" Resource provider on all subscriptions.
For each VM, enable diagnostics settings, specify a storage account, and check "Basic metrics"
 
There are "Standard metrics" (ie Host metrics), eg "[Host] Percentage CPU".
There are "Basic metrics" (ie Extended metrics), eg  "Memory percentage" / "Mem. percent available".
 
If "Microsoft.Insights" is not registered, then Standard metrics would not be available for Classic VMs (and in some cases, “Resource Manager” VMs), and Extended metrics would not be available for any VMs. This would result in an error such as: