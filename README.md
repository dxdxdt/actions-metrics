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
Updated: 2026-12-23T21:45:09.594526+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.700 |  |
| ap-east-1 | 0.537 |  |
| ap-east-2 | 0.479 |  |
| ap-northeast-1 | 0.396 |  |
| ap-northeast-2 | 0.473 |  |
| ap-northeast-3 | 0.417 |  |
| ap-south-1 | 0.660 |  |
| ap-south-2 | 0.690 |  |
| ap-southeast-1 | 0.599 |  |
| ap-southeast-2 | 0.524 |  |
| ap-southeast-3 | 0.631 |  |
| ap-southeast-4 | 0.553 |  |
| ap-southeast-5 | 0.609 |  |
| ap-southeast-6 | 0.661 |  |
| ap-southeast-7 | 0.672 |  |
| ca-central-1 | 0.145 | 18 |
| ca-west-1 | 0.199 |  |
| eu-central-1 | 0.355 |  |
| eu-central-2 | 0.368 |  |
| eu-north-1 | 0.400 |  |
| eu-south-1 | 0.371 |  |
| eu-south-2 | 0.363 |  |
| eu-west-1 | 0.294 |  |
| eu-west-2 | 0.324 |  |
| eu-west-3 | 0.337 |  |
| il-central-1 | 0.477 |  |
| me-central-1 | 0.635 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.681 |  |
| mx-central-1 | 0.147 |  |
| sa-east-1 | 0.434 |  |
| sa-west-1 | 0.442 |  |
| us-east-1 | 0.102 | 5220 |
| us-east-2 | 0.118 | 1739 |
| us-gov-east-1 | 0.134 | 1982 |
| us-gov-west-1 | 0.157 | 254 |
| us-west-1 | 0.125 | 4242 |
| us-west-2 | 0.154 | 206 |

