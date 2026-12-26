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
Updated: 2026-12-26T23:16:18.260955+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.750 |  |
| ap-east-1 | 0.506 |  |
| ap-east-2 | 0.456 |  |
| ap-northeast-1 | 0.367 |  |
| ap-northeast-2 | 0.429 |  |
| ap-northeast-3 | 0.375 |  |
| ap-south-1 | 0.675 |  |
| ap-south-2 | 0.669 |  |
| ap-southeast-1 | 0.576 |  |
| ap-southeast-2 | 0.489 |  |
| ap-southeast-3 | 0.618 |  |
| ap-southeast-4 | 0.524 |  |
| ap-southeast-5 | 0.589 |  |
| ap-southeast-6 | 0.659 |  |
| ap-southeast-7 | 0.651 |  |
| ca-central-1 | 0.145 | 18 |
| ca-west-1 | 0.107 |  |
| eu-central-1 | 0.384 |  |
| eu-central-2 | 0.388 |  |
| eu-north-1 | 0.420 |  |
| eu-south-1 | 0.408 |  |
| eu-south-2 | 0.399 |  |
| eu-west-1 | 0.315 |  |
| eu-west-2 | 0.346 |  |
| eu-west-3 | 0.362 |  |
| il-central-1 | 0.507 |  |
| me-central-1 | 0.703 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.643 |  |
| mx-central-1 | 0.171 |  |
| sa-east-1 | 0.472 |  |
| sa-west-1 | 0.473 |  |
| us-east-1 | 0.128 | 5222 |
| us-east-2 | 0.115 | 1741 |
| us-gov-east-1 | 0.121 | 1983 |
| us-gov-west-1 | 0.096 | 258 |
| us-west-1 | 0.115 | 4245 |
| us-west-2 | 0.096 | 207 |

