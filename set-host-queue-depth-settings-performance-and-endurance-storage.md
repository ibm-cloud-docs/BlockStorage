---

copyright:
  years: 2014, 2026
lastupdated: "2026-12-05"

keywords: Block Storage for Classic, performance tuning, host performance improvement,

subcollection: BlockStorage

---
{{site.data.keyword.attribute-definition-list}}

# Adjusting host queue depth settings
{: #hostqueuesettings}

Learn the recommended maximum host and application I/O queue depth settings for each {{site.data.keyword.blockstorageshort}} performance tier to optimize throughput and latency.
{: shortdesc}

| Performance tier | Maximum host queue depth |
|:------:|:------:|
| 0.25 IOPS per GB | 8 |
| 2 IOPS per GB | 24 |
| 4 IOPS per GB | 56 |
| 10 IOPS per GB | 56+ |
{: caption="Recommended queue depth for each IOPS tier" caption-side="bottom"}

The host setting doesn’t affect disk and controller latency. It affects only the latency that is observed by the host and application.

Queue depth that exceeds the listed numbers can increase host I/O latency, while queue depth less than the listed number can reduce host I/O performance. Because each application is different, adjustment and observation are required to achieve maximum storage performance.

Performance tuning is typically a trial-and-error process. For example, for the 10 IOPS per GB performance tier, the recommendation is to start at 56. Then, you can tune up in increments until you see diminishing gains. Then, you back off until you find a good balance of performance and latency.

Host queue depth is typically adjusted in the host bus adapter driver or the hypervisor, and sometimes in the application. Standard defaults such as 32 or 64 can cause excessive host or application latency.

When a single host or hypervisor accesses multiple performance tiers, set the queue depth for the fastest tier and monitor latency on the slowest tier.

If the slowest tier experiences unacceptable latency, adjust the queue depth until you find an acceptable balance between latency and performance for all tiers.
