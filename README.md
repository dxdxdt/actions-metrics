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
Updated: 2026-12-10T04:55:10.460700+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.681 |  |
| ap-east-1 | 0.573 |  |
| ap-east-2 | 0.520 |  |
| ap-northeast-1 | 0.433 |  |
| ap-northeast-2 | 0.530 |  |
| ap-northeast-3 | 0.451 |  |
| ap-south-1 | 0.646 |  |
| ap-south-2 | 0.689 |  |
| ap-southeast-1 | 0.629 |  |
| ap-southeast-2 | 0.549 |  |
| ap-southeast-3 | 0.680 |  |
| ap-southeast-4 | 0.606 |  |
| ap-southeast-5 | 0.645 |  |
| ap-southeast-6 | 0.585 |  |
| ap-southeast-7 | 0.707 |  |
| ca-central-1 | 0.108 | 18 |
| ca-west-1 | 0.167 |  |
| eu-central-1 | 0.337 |  |
| eu-central-2 | 0.348 |  |
| eu-north-1 | 0.373 |  |
| eu-south-1 | 0.347 |  |
| eu-south-2 | 0.343 |  |
| eu-west-1 | 0.284 |  |
| eu-west-2 | 0.308 |  |
| eu-west-3 | 0.320 |  |
| il-central-1 | 0.459 |  |
| me-central-1 | 0.625 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.653 |  |
| mx-central-1 | 0.165 |  |
| sa-east-1 | 0.414 |  |
| sa-west-1 | 0.428 |  |
| us-east-1 | 0.077 | 5204 |
| us-east-2 | 0.088 | 1734 |
| us-gov-east-1 | 0.101 | 1976 |
| us-gov-west-1 | 0.192 | 252 |
| us-west-1 | 0.148 | 4235 |
| us-west-2 | 0.193 | 201 |

