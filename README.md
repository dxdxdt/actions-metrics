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
Updated: 2026-12-16T06:14:20.094745+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.674 |  |
| ap-east-1 | 0.571 |  |
| ap-east-2 | 0.526 |  |
| ap-northeast-1 | 0.437 |  |
| ap-northeast-2 | 0.518 |  |
| ap-northeast-3 | 0.457 |  |
| ap-south-1 | 0.697 |  |
| ap-south-2 | 0.713 |  |
| ap-southeast-1 | 0.628 |  |
| ap-southeast-2 | 0.553 |  |
| ap-southeast-3 | 0.673 |  |
| ap-southeast-4 | 0.615 |  |
| ap-southeast-5 | 0.644 |  |
| ap-southeast-6 | 0.580 |  |
| ap-southeast-7 | 0.704 |  |
| ca-central-1 | 0.093 | 18 |
| ca-west-1 | 0.140 |  |
| eu-central-1 | 0.336 |  |
| eu-central-2 | 0.354 |  |
| eu-north-1 | 0.370 |  |
| eu-south-1 | 0.355 |  |
| eu-south-2 | 0.355 |  |
| eu-west-1 | 0.274 |  |
| eu-west-2 | 0.299 |  |
| eu-west-3 | 0.321 |  |
| il-central-1 | 0.448 |  |
| me-central-1 | 0.611 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.646 |  |
| mx-central-1 | 0.159 |  |
| sa-east-1 | 0.414 |  |
| sa-west-1 | 0.421 |  |
| us-east-1 | 0.068 | 5208 |
| us-east-2 | 0.078 | 1736 |
| us-gov-east-1 | 0.080 | 1978 |
| us-gov-west-1 | 0.195 | 252 |
| us-west-1 | 0.150 | 4236 |
| us-west-2 | 0.193 | 201 |

