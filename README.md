# Github Actions Metrics
Information on Github hosted runners like the Azure region they run on is
necessary info when optimising CD/CI pipelines(especially network latencies and
route path bandwidth). Github does not disclose it so I did it myself.

Using this info, place the resources(DB, object storage, other instances) near
the runners are usually run.

A few pieces of info I could gather online:

- Azure doesn't provide a list of VM service endpoints like AWS
- Github-hosted Actions runners are actually Azure VMs (surprisingly, not in a
  container)
- Github is hosted in the data centre somewhere in the US, probably in the same
  data centre where Azure is present

Microsoft definitely has more points of presence than any other cloud service
providers, but there's no official list of data center endpoints to ping. If you
look at the map,

<a href="https://aws.amazon.com/about-aws/global-infrastructure/regions_az/">
<img src="image.png" style="width: 500px;">
</a>
<a href="https://datacenters.microsoft.com/globe/explore">
<img src="image-1.png" style="width: 500px;">
</a>

they're close enough. For most devs, all that matters is probably how close
their S3 buckets are to the Github Actions runners. Some AWS and Azure regions
are under the same roof, but then again, no official data.

## DATA
Updated: 2026-12-26T15:26:42.024088+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.742 |  |
| ap-east-1 | 0.507 |  |
| ap-east-2 | 0.461 |  |
| ap-northeast-1 | 0.374 |  |
| ap-northeast-2 | 0.443 |  |
| ap-northeast-3 | 0.386 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.701 |  |
| ap-southeast-1 | 0.571 |  |
| ap-southeast-2 | 0.495 |  |
| ap-southeast-3 | 0.613 |  |
| ap-southeast-4 | 0.546 |  |
| ap-southeast-5 | 0.583 |  |
| ap-southeast-6 | 0.592 |  |
| ap-southeast-7 | 0.649 |  |
| ca-central-1 | 0.143 | 18 |
| ca-west-1 | 0.123 |  |
| eu-central-1 | 0.384 |  |
| eu-central-2 | 0.389 |  |
| eu-north-1 | 0.425 |  |
| eu-south-1 | 0.399 |  |
| eu-south-2 | 0.397 |  |
| eu-west-1 | 0.320 |  |
| eu-west-2 | 0.349 |  |
| eu-west-3 | 0.362 |  |
| il-central-1 | 0.503 |  |
| me-central-1 | 0.676 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.678 |  |
| mx-central-1 | 0.153 |  |
| sa-east-1 | 0.483 |  |
| sa-west-1 | 0.477 |  |
| us-east-1 | 0.135 | 5221 |
| us-east-2 | 0.113 | 1741 |
| us-gov-east-1 | 0.113 | 1983 |
| us-gov-west-1 | 0.114 | 257 |
| us-west-1 | 0.106 | 4245 |
| us-west-2 | 0.113 | 207 |

