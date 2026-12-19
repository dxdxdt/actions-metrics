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
Updated: 2026-12-19T15:17:11.248384+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.728 |  |
| ap-east-1 | 0.520 |  |
| ap-east-2 | 0.474 |  |
| ap-northeast-1 | 0.386 |  |
| ap-northeast-2 | 0.460 |  |
| ap-northeast-3 | 0.401 |  |
| ap-south-1 | 0.714 |  |
| ap-south-2 | 0.721 |  |
| ap-southeast-1 | 0.589 |  |
| ap-southeast-2 | 0.504 |  |
| ap-southeast-3 | 0.629 |  |
| ap-southeast-4 | 0.559 |  |
| ap-southeast-5 | 0.600 |  |
| ap-southeast-6 | 0.540 |  |
| ap-southeast-7 | 0.665 |  |
| ca-central-1 | 0.131 | 18 |
| ca-west-1 | 0.132 |  |
| eu-central-1 | 0.377 |  |
| eu-central-2 | 0.388 |  |
| eu-north-1 | 0.402 |  |
| eu-south-1 | 0.388 |  |
| eu-south-2 | 0.376 |  |
| eu-west-1 | 0.302 |  |
| eu-west-2 | 0.339 |  |
| eu-west-3 | 0.354 |  |
| il-central-1 | 0.490 |  |
| me-central-1 | 0.735 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.715 |  |
| mx-central-1 | 0.166 |  |
| sa-east-1 | 0.470 |  |
| sa-west-1 | 0.470 |  |
| us-east-1 | 0.122 | 5213 |
| us-east-2 | 0.105 | 1738 |
| us-gov-east-1 | 0.096 | 1980 |
| us-gov-west-1 | 0.125 | 253 |
| us-west-1 | 0.112 | 4236 |
| us-west-2 | 0.127 | 205 |

