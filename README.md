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
Updated: 2026-12-09T01:32:37.696445+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.758 |  |
| ap-east-1 | 0.508 |  |
| ap-east-2 | 0.462 |  |
| ap-northeast-1 | 0.376 |  |
| ap-northeast-2 | 0.535 |  |
| ap-northeast-3 | 0.398 |  |
| ap-south-1 | 0.685 |  |
| ap-south-2 | 0.691 |  |
| ap-southeast-1 | 0.566 |  |
| ap-southeast-2 | 0.486 |  |
| ap-southeast-3 | 0.609 |  |
| ap-southeast-4 | 0.546 |  |
| ap-southeast-5 | 0.580 |  |
| ap-southeast-6 | 0.512 |  |
| ap-southeast-7 | 0.643 |  |
| ca-central-1 | 0.173 | 18 |
| ca-west-1 | 0.192 |  |
| eu-central-1 | 0.415 |  |
| eu-central-2 | 0.422 |  |
| eu-north-1 | 0.441 |  |
| eu-south-1 | 0.413 |  |
| eu-south-2 | 0.412 |  |
| eu-west-1 | 0.344 |  |
| eu-west-2 | 0.367 |  |
| eu-west-3 | 0.389 |  |
| il-central-1 | 0.530 |  |
| me-central-1 | 0.684 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.711 |  |
| mx-central-1 | 0.167 |  |
| sa-east-1 | 0.490 |  |
| sa-west-1 | 0.495 |  |
| us-east-1 | 0.153 | 5203 |
| us-east-2 | 0.145 | 1734 |
| us-gov-east-1 | 0.149 | 1975 |
| us-gov-west-1 | 0.119 | 252 |
| us-west-1 | 0.077 | 4235 |
| us-west-2 | 0.121 | 201 |

