# Hardware and networking field notes

[Md. Arafat Islam](https://github.com/arafatislam41) &nbsp; / &nbsp; [Storage](#drive-health) · [Ethernet](#ethernet) · [Support handover](#support-handover)

The examples below illustrate my troubleshooting approach. The readings and support record are examples, with no customer data.

## Drive health

### A SMART warning appears, but Windows still starts

My first priority is the data. I check whether there is a current, usable backup. If the drive is readable, I prioritize copying irreplaceable files before running tests. If it is failing to read and the only copy is important, I pause and discuss recovery options with the owner.

**Identify the physical disk.** I match the model, capacity and device identifier to the affected disk. A drive letter alone can point to a different volume after a configuration change.

On Windows, I start with these read-only PowerShell queries where the storage provider supports them.

```powershell
Get-PhysicalDisk |
    Select-Object DeviceId, FriendlyName, BusType, MediaType, Size, HealthStatus

Get-PhysicalDisk | Get-StorageReliabilityCounter |
    Select-Object DeviceId, Temperature, PowerOnHours, Wear,
                  ReadErrorsUncorrected, WriteErrorsUncorrected
```

**Compare like with like.** I keep the timestamp and source of each reading. If a value is blank, I record it as unavailable. A missing reading tells me nothing about whether the counter is zero.

| Example observation | What I would check next |
| --- | --- |
| Two drives have the same model and capacity | Verify the serial privately before comparing their history. |
| Uncorrected read errors rose between two samples | Confirm the disk identity, check backup status and review the drive vendor’s diagnostics. |
| The OS shows a healthy status after a SMART alert | Preserve the original warning and investigate it before closing the case. |

[Seagate guidance on SMART errors](https://www.seagate.com/support/kb/my-system-reported-a-smart-error-on-the-drive-184619en/) · [Windows disk inventory](https://learn.microsoft.com/en-us/powershell/module/storage/get-physicaldisk) · [Storage counters](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter)

## Ethernet

### Why does a gigabit adapter show 100 Mbps?

I separate the speed negotiated between the PC and the next Ethernet port from internet throughput. A speed test alone cannot tell me which cable or port to check.

```powershell
Get-NetAdapter -Physical | Select-Object Name, Status, LinkSpeed
```

I check that the adapter and the specific port both support gigabit Ethernet and that auto-negotiation is enabled. Then I change one thing at a time and read the link speed again.

| Test | What stays the same | What the result tells me |
| --- | --- | --- |
| Replace one patch cable with a known-good one. | PC and switch port | If gigabit returns, recheck the original cable and its connectors. |
| Move to a known-good gigabit port. | PC and replacement cable | If gigabit returns only on this port, inspect the original port and its configuration. |
| Try a second gigabit-capable PC. | Cable and port | If only the first PC stays at 100 Mbps, check its jack, adapter settings and driver. |

If a cable runs through a wall socket or patch panel, a short direct connection can help isolate that whole section. I record which parts were bypassed. A successful bypass alone cannot identify the failed component.

Once the link reaches 1 Gbps, I check a local transfer separately. If internet service still feels slow, I investigate that as a separate issue.

[Intel Ethernet troubleshooting](https://www.intel.com/content/www/us/en/support/articles/000035045/network-and-i-o.html) · [Link speed and cabling](https://www.intel.com/content/www/us/en/support/articles/000058908/ethernet-products.html) · [Windows adapter information](https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter)

## Support handover

### A short record another technician can use

Here is a sample handover for the Ethernet example.

| Item | Example entry |
| --- | --- |
| Reported symptom | A desktop transfers files slowly over a wired connection. |
| Scope | One desktop is affected. A second PC on the same switch links at 1 Gbps. |
| Starting condition | The affected adapter reports 100 Mbps. Both endpoints support gigabit. |
| Change | Replaced only the desk patch cable. Kept the original adapter and switch port. |
| Verification | The link negotiated at 1 Gbps after reconnecting. The user repeated the same local transfer and confirmed the improvement. |
| Follow-up | Label the removed cable for testing. No adapter or driver change was needed. |

I leave credentials, full device serials and personal files out of shared notes. For a recurring issue, I keep the before-and-after readings with the ticket.

[Back to my profile](https://github.com/arafatislam41) · [My hobby projects](https://github.com/arafatislam41/arafatislam41/blob/main/Engineering.md)
