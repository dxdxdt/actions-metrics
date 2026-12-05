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
Updated: 2026-12-05T00:25:13.434287+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.699 |  |
| ap-east-1 | 0.552 |  |
| ap-east-2 | 0.510 |  |
| ap-northeast-1 | 0.421 |  |
| ap-northeast-2 | 0.500 |  |
| ap-northeast-3 | 0.441 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.708 |  |
| ap-southeast-1 | 0.616 |  |
| ap-southeast-2 | 0.535 |  |
| ap-southeast-3 | 0.655 |  |
| ap-southeast-4 | 0.599 |  |
| ap-southeast-5 | 0.627 |  |
| ap-southeast-6 | 0.564 |  |
| ap-southeast-7 | 0.688 |  |
| ca-central-1 | 0.129 | 18 |
| ca-west-1 | 0.199 |  |
| eu-central-1 | 0.363 |  |
| eu-central-2 | 0.365 |  |
| eu-north-1 | 0.393 |  |
| eu-south-1 | 0.368 |  |
| eu-south-2 | 0.361 |  |
| eu-west-1 | 0.290 |  |
| eu-west-2 | 0.317 |  |
| eu-west-3 | 0.336 |  |
| il-central-1 | 0.466 |  |
| me-central-1 | 0.619 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.654 |  |
| mx-central-1 | 0.165 |  |
| sa-east-1 | 0.437 |  |
| sa-west-1 | 0.453 |  |
| us-east-1 | 0.091 | 5199 |
| us-east-2 | 0.083 | 1733 |
| us-gov-east-1 | 0.101 | 1972 |
| us-gov-west-1 | 0.173 | 252 |
| us-west-1 | 0.133 | 4232 |
| us-west-2 | 0.175 | 201 |

