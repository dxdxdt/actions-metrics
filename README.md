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
Updated: 2026-12-04T17:35:37.436947+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.693 |  |
| ap-east-1 | 0.560 |  |
| ap-east-2 | 0.516 |  |
| ap-northeast-1 | 0.427 |  |
| ap-northeast-2 | 0.505 |  |
| ap-northeast-3 | 0.449 |  |
| ap-south-1 | 0.657 |  |
| ap-south-2 | 0.685 |  |
| ap-southeast-1 | 0.629 |  |
| ap-southeast-2 | 0.538 |  |
| ap-southeast-3 | 0.660 |  |
| ap-southeast-4 | 0.602 |  |
| ap-southeast-5 | 0.633 |  |
| ap-southeast-6 | 0.579 |  |
| ap-southeast-7 | 0.694 |  |
| ca-central-1 | 0.118 | 18 |
| ca-west-1 | 0.214 |  |
| eu-central-1 | 0.350 |  |
| eu-central-2 | 0.354 |  |
| eu-north-1 | 0.373 |  |
| eu-south-1 | 0.364 |  |
| eu-south-2 | 0.358 |  |
| eu-west-1 | 0.286 |  |
| eu-west-2 | 0.309 |  |
| eu-west-3 | 0.330 |  |
| il-central-1 | 0.463 |  |
| me-central-1 | 0.619 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.656 |  |
| mx-central-1 | 0.194 |  |
| sa-east-1 | 0.421 |  |
| sa-west-1 | 0.439 |  |
| us-east-1 | 0.087 | 5199 |
| us-east-2 | 0.099 | 1732 |
| us-gov-east-1 | 0.110 | 1972 |
| us-gov-west-1 | 0.180 | 252 |
| us-west-1 | 0.143 | 4232 |
| us-west-2 | 0.180 | 201 |

