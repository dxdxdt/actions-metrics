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
Updated: 2026-12-08T15:03:15.293291+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.703 |  |
| ap-east-1 | 0.553 |  |
| ap-east-2 | 0.507 |  |
| ap-northeast-1 | 0.421 |  |
| ap-northeast-2 | 0.499 |  |
| ap-northeast-3 | 0.439 |  |
| ap-south-1 | 0.673 |  |
| ap-south-2 | 0.726 |  |
| ap-southeast-1 | 0.613 |  |
| ap-southeast-2 | 0.546 |  |
| ap-southeast-3 | 0.653 |  |
| ap-southeast-4 | 0.603 |  |
| ap-southeast-5 | 0.627 |  |
| ap-southeast-6 | 0.573 |  |
| ap-southeast-7 | 0.689 |  |
| ca-central-1 | 0.117 | 18 |
| ca-west-1 | 0.143 |  |
| eu-central-1 | 0.360 |  |
| eu-central-2 | 0.370 |  |
| eu-north-1 | 0.392 |  |
| eu-south-1 | 0.362 |  |
| eu-south-2 | 0.355 |  |
| eu-west-1 | 0.293 |  |
| eu-west-2 | 0.319 |  |
| eu-west-3 | 0.339 |  |
| il-central-1 | 0.469 |  |
| me-central-1 | 0.637 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.658 |  |
| mx-central-1 | 0.140 |  |
| sa-east-1 | 0.435 |  |
| sa-west-1 | 0.438 |  |
| us-east-1 | 0.091 | 5203 |
| us-east-2 | 0.092 | 1734 |
| us-gov-east-1 | 0.086 | 1975 |
| us-gov-west-1 | 0.168 | 252 |
| us-west-1 | 0.133 | 4234 |
| us-west-2 | 0.171 | 201 |

