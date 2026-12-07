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
Updated: 2026-12-07T03:55:08.582744+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.712 |  |
| ap-east-1 | 0.540 |  |
| ap-east-2 | 0.489 |  |
| ap-northeast-1 | 0.406 |  |
| ap-northeast-2 | 0.480 |  |
| ap-northeast-3 | 0.423 |  |
| ap-south-1 | 0.690 |  |
| ap-south-2 | 0.736 |  |
| ap-southeast-1 | 0.599 |  |
| ap-southeast-2 | 0.522 |  |
| ap-southeast-3 | 0.643 |  |
| ap-southeast-4 | 0.581 |  |
| ap-southeast-5 | 0.617 |  |
| ap-southeast-6 | 0.548 |  |
| ap-southeast-7 | 0.677 |  |
| ca-central-1 | 0.131 | 18 |
| ca-west-1 | 0.188 |  |
| eu-central-1 | 0.381 |  |
| eu-central-2 | 0.391 |  |
| eu-north-1 | 0.407 |  |
| eu-south-1 | 0.383 |  |
| eu-south-2 | 0.375 |  |
| eu-west-1 | 0.316 |  |
| eu-west-2 | 0.335 |  |
| eu-west-3 | 0.348 |  |
| il-central-1 | 0.482 |  |
| me-central-1 | 0.635 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.669 |  |
| mx-central-1 | 0.144 |  |
| sa-east-1 | 0.456 |  |
| sa-west-1 | 0.451 |  |
| us-east-1 | 0.113 | 5202 |
| us-east-2 | 0.103 | 1734 |
| us-gov-east-1 | 0.114 | 1973 |
| us-gov-west-1 | 0.167 | 252 |
| us-west-1 | 0.122 | 4234 |
| us-west-2 | 0.169 | 201 |

