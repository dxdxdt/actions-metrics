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
Updated: 2026-12-30T22:36:46.187756+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.675 |  |
| ap-east-1 | 0.571 |  |
| ap-east-2 | 0.524 |  |
| ap-northeast-1 | 0.438 |  |
| ap-northeast-2 | 0.514 |  |
| ap-northeast-3 | 0.457 |  |
| ap-south-1 | 0.681 |  |
| ap-south-2 | 0.718 |  |
| ap-southeast-1 | 0.627 |  |
| ap-southeast-2 | 0.556 |  |
| ap-southeast-3 | 0.671 |  |
| ap-southeast-4 | 0.609 |  |
| ap-southeast-5 | 0.643 |  |
| ap-southeast-6 | 0.607 |  |
| ap-southeast-7 | 0.702 |  |
| ca-central-1 | 0.092 | 19 |
| ca-west-1 | 0.129 |  |
| eu-central-1 | 0.339 |  |
| eu-central-2 | 0.345 |  |
| eu-north-1 | 0.368 |  |
| eu-south-1 | 0.348 |  |
| eu-south-2 | 0.337 |  |
| eu-west-1 | 0.267 |  |
| eu-west-2 | 0.294 |  |
| eu-west-3 | 0.315 |  |
| il-central-1 | 0.452 |  |
| me-central-1 | 0.609 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.651 |  |
| mx-central-1 | 0.153 |  |
| sa-east-1 | 0.410 |  |
| sa-west-1 | 0.445 |  |
| us-east-1 | 0.074 | 5229 |
| us-east-2 | 0.079 | 1743 |
| us-gov-east-1 | 0.075 | 1986 |
| us-gov-west-1 | 0.194 | 259 |
| us-west-1 | 0.149 | 4245 |
| us-west-2 | 0.195 | 207 |

