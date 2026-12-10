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
Updated: 2026-12-10T20:28:22.679221+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.656 |  |
| ap-east-1 | 0.591 |  |
| ap-east-2 | 0.539 |  |
| ap-northeast-1 | 0.452 |  |
| ap-northeast-2 | 0.538 |  |
| ap-northeast-3 | 0.470 |  |
| ap-south-1 | 0.631 |  |
| ap-south-2 | 0.676 |  |
| ap-southeast-1 | 0.651 |  |
| ap-southeast-2 | 0.567 |  |
| ap-southeast-3 | 0.701 |  |
| ap-southeast-4 | 0.625 |  |
| ap-southeast-5 | 0.663 |  |
| ap-southeast-6 | 0.606 |  |
| ap-southeast-7 | 0.726 |  |
| ca-central-1 | 0.090 | 18 |
| ca-west-1 | 0.170 |  |
| eu-central-1 | 0.311 |  |
| eu-central-2 | 0.330 |  |
| eu-north-1 | 0.355 |  |
| eu-south-1 | 0.330 |  |
| eu-south-2 | 0.317 |  |
| eu-west-1 | 0.260 |  |
| eu-west-2 | 0.283 |  |
| eu-west-3 | 0.296 |  |
| il-central-1 | 0.433 |  |
| me-central-1 | 0.596 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.629 |  |
| mx-central-1 | 0.176 |  |
| sa-east-1 | 0.386 |  |
| sa-west-1 | 0.396 |  |
| us-east-1 | 0.053 | 5205 |
| us-east-2 | 0.074 | 1734 |
| us-gov-east-1 | 0.087 | 1976 |
| us-gov-west-1 | 0.217 | 252 |
| us-west-1 | 0.170 | 4235 |
| us-west-2 | 0.217 | 201 |

