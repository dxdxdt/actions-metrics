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
Updated: 2026-12-13T08:19:20.278975+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.654 |  |
| ap-east-1 | 0.583 |  |
| ap-east-2 | 0.532 |  |
| ap-northeast-1 | 0.446 |  |
| ap-northeast-2 | 0.522 |  |
| ap-northeast-3 | 0.467 |  |
| ap-south-1 | 0.650 |  |
| ap-south-2 | 0.707 |  |
| ap-southeast-1 | 0.641 |  |
| ap-southeast-2 | 0.562 |  |
| ap-southeast-3 | 0.686 |  |
| ap-southeast-4 | 0.623 |  |
| ap-southeast-5 | 0.657 |  |
| ap-southeast-6 | 0.593 |  |
| ap-southeast-7 | 0.720 |  |
| ca-central-1 | 0.096 | 18 |
| ca-west-1 | 0.155 |  |
| eu-central-1 | 0.316 |  |
| eu-central-2 | 0.329 |  |
| eu-north-1 | 0.363 |  |
| eu-south-1 | 0.329 |  |
| eu-south-2 | 0.337 |  |
| eu-west-1 | 0.261 |  |
| eu-west-2 | 0.290 |  |
| eu-west-3 | 0.299 |  |
| il-central-1 | 0.433 |  |
| me-central-1 | 0.588 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.633 |  |
| mx-central-1 | 0.163 |  |
| sa-east-1 | 0.392 |  |
| sa-west-1 | 0.394 |  |
| us-east-1 | 0.058 | 5206 |
| us-east-2 | 0.077 | 1734 |
| us-gov-east-1 | 0.076 | 1978 |
| us-gov-west-1 | 0.209 | 252 |
| us-west-1 | 0.164 | 4236 |
| us-west-2 | 0.210 | 201 |

