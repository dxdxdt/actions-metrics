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
Updated: 2026-12-12T03:53:17.445059+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.677 |  |
| ap-east-1 | 0.567 |  |
| ap-east-2 | 0.518 |  |
| ap-northeast-1 | 0.431 |  |
| ap-northeast-2 | 0.512 |  |
| ap-northeast-3 | 0.456 |  |
| ap-south-1 | 0.691 |  |
| ap-south-2 | 0.709 |  |
| ap-southeast-1 | 0.621 |  |
| ap-southeast-2 | 0.546 |  |
| ap-southeast-3 | 0.671 |  |
| ap-southeast-4 | 0.611 |  |
| ap-southeast-5 | 0.637 |  |
| ap-southeast-6 | 0.575 |  |
| ap-southeast-7 | 0.700 |  |
| ca-central-1 | 0.105 | 18 |
| ca-west-1 | 0.150 |  |
| eu-central-1 | 0.332 |  |
| eu-central-2 | 0.355 |  |
| eu-north-1 | 0.366 |  |
| eu-south-1 | 0.351 |  |
| eu-south-2 | 0.341 |  |
| eu-west-1 | 0.280 |  |
| eu-west-2 | 0.303 |  |
| eu-west-3 | 0.313 |  |
| il-central-1 | 0.460 |  |
| me-central-1 | 0.603 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.656 |  |
| mx-central-1 | 0.161 |  |
| sa-east-1 | 0.409 |  |
| sa-west-1 | 0.422 |  |
| us-east-1 | 0.079 | 5205 |
| us-east-2 | 0.088 | 1734 |
| us-gov-east-1 | 0.084 | 1977 |
| us-gov-west-1 | 0.194 | 252 |
| us-west-1 | 0.148 | 4236 |
| us-west-2 | 0.190 | 201 |

