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
Updated: 2026-12-09T13:59:15.412156+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.730 |  |
| ap-east-1 | 0.526 |  |
| ap-east-2 | 0.481 |  |
| ap-northeast-1 | 0.396 |  |
| ap-northeast-2 | 0.516 |  |
| ap-northeast-3 | 0.414 |  |
| ap-south-1 | 0.685 |  |
| ap-south-2 | 0.707 |  |
| ap-southeast-1 | 0.589 |  |
| ap-southeast-2 | 0.511 |  |
| ap-southeast-3 | 0.629 |  |
| ap-southeast-4 | 0.569 |  |
| ap-southeast-5 | 0.599 |  |
| ap-southeast-6 | 0.537 |  |
| ap-southeast-7 | 0.661 |  |
| ca-central-1 | 0.141 | 18 |
| ca-west-1 | 0.163 |  |
| eu-central-1 | 0.388 |  |
| eu-central-2 | 0.395 |  |
| eu-north-1 | 0.413 |  |
| eu-south-1 | 0.389 |  |
| eu-south-2 | 0.389 |  |
| eu-west-1 | 0.333 |  |
| eu-west-2 | 0.351 |  |
| eu-west-3 | 0.366 |  |
| il-central-1 | 0.506 |  |
| me-central-1 | 0.659 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.689 |  |
| mx-central-1 | 0.149 |  |
| sa-east-1 | 0.470 |  |
| sa-west-1 | 0.479 |  |
| us-east-1 | 0.120 | 5203 |
| us-east-2 | 0.121 | 1734 |
| us-gov-east-1 | 0.116 | 1976 |
| us-gov-west-1 | 0.142 | 252 |
| us-west-1 | 0.100 | 4235 |
| us-west-2 | 0.143 | 201 |

