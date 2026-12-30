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
Updated: 2026-12-30T16:43:51.733766+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.675 |  |
| ap-east-1 | 0.568 |  |
| ap-east-2 | 0.521 |  |
| ap-northeast-1 | 0.431 |  |
| ap-northeast-2 | 0.510 |  |
| ap-northeast-3 | 0.452 |  |
| ap-south-1 | 0.671 |  |
| ap-south-2 | 0.730 |  |
| ap-southeast-1 | 0.625 |  |
| ap-southeast-2 | 0.550 |  |
| ap-southeast-3 | 0.665 |  |
| ap-southeast-4 | 0.596 |  |
| ap-southeast-5 | 0.641 |  |
| ap-southeast-6 | 0.629 |  |
| ap-southeast-7 | 0.699 |  |
| ca-central-1 | 0.102 | 19 |
| ca-west-1 | 0.150 |  |
| eu-central-1 | 0.343 |  |
| eu-central-2 | 0.344 |  |
| eu-north-1 | 0.363 |  |
| eu-south-1 | 0.354 |  |
| eu-south-2 | 0.336 |  |
| eu-west-1 | 0.270 |  |
| eu-west-2 | 0.295 |  |
| eu-west-3 | 0.312 |  |
| il-central-1 | 0.454 |  |
| me-central-1 | 0.603 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.655 |  |
| mx-central-1 | 0.147 |  |
| sa-east-1 | 0.404 |  |
| sa-west-1 | 0.427 |  |
| us-east-1 | 0.068 | 5229 |
| us-east-2 | 0.086 | 1743 |
| us-gov-east-1 | 0.086 | 1985 |
| us-gov-west-1 | 0.191 | 259 |
| us-west-1 | 0.147 | 4245 |
| us-west-2 | 0.191 | 207 |

