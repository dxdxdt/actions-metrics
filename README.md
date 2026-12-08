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
Updated: 2026-12-08T03:55:00.952854+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.702 |  |
| ap-east-1 | 0.560 |  |
| ap-east-2 | 0.511 |  |
| ap-northeast-1 | 0.422 |  |
| ap-northeast-2 | 0.502 |  |
| ap-northeast-3 | 0.444 |  |
| ap-south-1 | 0.663 |  |
| ap-south-2 | 0.724 |  |
| ap-southeast-1 | 0.621 |  |
| ap-southeast-2 | 0.556 |  |
| ap-southeast-3 | 0.657 |  |
| ap-southeast-4 | 0.610 |  |
| ap-southeast-5 | 0.633 |  |
| ap-southeast-6 | 0.579 |  |
| ap-southeast-7 | 0.699 |  |
| ca-central-1 | 0.102 | 18 |
| ca-west-1 | 0.156 |  |
| eu-central-1 | 0.357 |  |
| eu-central-2 | 0.356 |  |
| eu-north-1 | 0.397 |  |
| eu-south-1 | 0.362 |  |
| eu-south-2 | 0.346 |  |
| eu-west-1 | 0.289 |  |
| eu-west-2 | 0.310 |  |
| eu-west-3 | 0.334 |  |
| il-central-1 | 0.466 |  |
| me-central-1 | 0.625 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.655 |  |
| mx-central-1 | 0.143 |  |
| sa-east-1 | 0.413 |  |
| sa-west-1 | 0.420 |  |
| us-east-1 | 0.084 | 5203 |
| us-east-2 | 0.084 | 1734 |
| us-gov-east-1 | 0.084 | 1974 |
| us-gov-west-1 | 0.169 | 252 |
| us-west-1 | 0.141 | 4234 |
| us-west-2 | 0.174 | 201 |

