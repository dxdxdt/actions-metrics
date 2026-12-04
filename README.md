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
Updated: 2026-12-04T08:48:34.737322+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.756 |  |
| ap-east-1 | 0.504 |  |
| ap-east-2 | 0.461 |  |
| ap-northeast-1 | 0.372 |  |
| ap-northeast-2 | 0.452 |  |
| ap-northeast-3 | 0.393 |  |
| ap-south-1 | 0.676 |  |
| ap-south-2 | 0.686 |  |
| ap-southeast-1 | 0.563 |  |
| ap-southeast-2 | 0.479 |  |
| ap-southeast-3 | 0.603 |  |
| ap-southeast-4 | 0.546 |  |
| ap-southeast-5 | 0.581 |  |
| ap-southeast-6 | 0.517 |  |
| ap-southeast-7 | 0.639 |  |
| ca-central-1 | 0.174 | 18 |
| ca-west-1 | 0.198 |  |
| eu-central-1 | 0.413 |  |
| eu-central-2 | 0.421 |  |
| eu-north-1 | 0.435 |  |
| eu-south-1 | 0.417 |  |
| eu-south-2 | 0.420 |  |
| eu-west-1 | 0.353 |  |
| eu-west-2 | 0.371 |  |
| eu-west-3 | 0.396 |  |
| il-central-1 | 0.524 |  |
| me-central-1 | 0.690 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.727 |  |
| mx-central-1 | 0.197 |  |
| sa-east-1 | 0.489 |  |
| sa-west-1 | 0.509 |  |
| us-east-1 | 0.154 | 5198 |
| us-east-2 | 0.150 | 1732 |
| us-gov-east-1 | 0.149 | 1972 |
| us-gov-west-1 | 0.120 | 252 |
| us-west-1 | 0.075 | 4232 |
| us-west-2 | 0.120 | 201 |

