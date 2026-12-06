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
Updated: 2026-12-06T22:13:05.589929+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.724 |  |
| ap-east-1 | 0.530 |  |
| ap-east-2 | 0.481 |  |
| ap-northeast-1 | 0.394 |  |
| ap-northeast-2 | 0.467 |  |
| ap-northeast-3 | 0.411 |  |
| ap-south-1 | 0.693 |  |
| ap-south-2 | 0.729 |  |
| ap-southeast-1 | 0.589 |  |
| ap-southeast-2 | 0.514 |  |
| ap-southeast-3 | 0.637 |  |
| ap-southeast-4 | 0.569 |  |
| ap-southeast-5 | 0.609 |  |
| ap-southeast-6 | 0.546 |  |
| ap-southeast-7 | 0.669 |  |
| ca-central-1 | 0.160 | 18 |
| ca-west-1 | 0.217 |  |
| eu-central-1 | 0.382 |  |
| eu-central-2 | 0.395 |  |
| eu-north-1 | 0.425 |  |
| eu-south-1 | 0.401 |  |
| eu-south-2 | 0.386 |  |
| eu-west-1 | 0.328 |  |
| eu-west-2 | 0.350 |  |
| eu-west-3 | 0.361 |  |
| il-central-1 | 0.504 |  |
| me-central-1 | 0.653 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.688 |  |
| mx-central-1 | 0.147 |  |
| sa-east-1 | 0.452 |  |
| sa-west-1 | 0.456 |  |
| us-east-1 | 0.124 | 5202 |
| us-east-2 | 0.146 | 1733 |
| us-gov-east-1 | 0.140 | 1973 |
| us-gov-west-1 | 0.164 | 252 |
| us-west-1 | 0.116 | 4234 |
| us-west-2 | 0.164 | 201 |

