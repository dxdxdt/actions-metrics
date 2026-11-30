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
Updated: 2026-11-30T23:50:45.368913+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.762 |  |
| ap-east-1 | 0.491 |  |
| ap-east-2 | 0.448 |  |
| ap-northeast-1 | 0.357 |  |
| ap-northeast-2 | 0.435 |  |
| ap-northeast-3 | 0.377 |  |
| ap-south-1 | 0.671 |  |
| ap-south-2 | 0.677 |  |
| ap-southeast-1 | 0.547 |  |
| ap-southeast-2 | 0.493 |  |
| ap-southeast-3 | 0.592 |  |
| ap-southeast-4 | 0.548 |  |
| ap-southeast-5 | 0.564 |  |
| ap-southeast-6 | 0.512 |  |
| ap-southeast-7 | 0.627 |  |
| ca-central-1 | 0.175 | 18 |
| ca-west-1 | 0.160 |  |
| eu-central-1 | 0.404 |  |
| eu-central-2 | 0.413 |  |
| eu-north-1 | 0.433 |  |
| eu-south-1 | 0.417 |  |
| eu-south-2 | 0.421 |  |
| eu-west-1 | 0.353 |  |
| eu-west-2 | 0.373 |  |
| eu-west-3 | 0.387 |  |
| il-central-1 | 0.523 |  |
| me-central-1 | 0.675 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.711 |  |
| mx-central-1 | 0.186 |  |
| sa-east-1 | 0.502 |  |
| sa-west-1 | 0.519 |  |
| us-east-1 | 0.155 | 5198 |
| us-east-2 | 0.134 | 1732 |
| us-gov-east-1 | 0.143 | 1970 |
| us-gov-west-1 | 0.110 | 252 |
| us-west-1 | 0.105 | 4230 |
| us-west-2 | 0.108 | 201 |

