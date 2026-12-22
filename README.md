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
Updated: 2026-12-22T21:46:07.954944+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.672 |  |
| ap-east-1 | 0.574 |  |
| ap-east-2 | 0.517 |  |
| ap-northeast-1 | 0.429 |  |
| ap-northeast-2 | 0.506 |  |
| ap-northeast-3 | 0.449 |  |
| ap-south-1 | 0.649 |  |
| ap-south-2 | 0.679 |  |
| ap-southeast-1 | 0.629 |  |
| ap-southeast-2 | 0.547 |  |
| ap-southeast-3 | 0.671 |  |
| ap-southeast-4 | 0.585 |  |
| ap-southeast-5 | 0.643 |  |
| ap-southeast-6 | 0.645 |  |
| ap-southeast-7 | 0.706 |  |
| ca-central-1 | 0.105 | 18 |
| ca-west-1 | 0.150 |  |
| eu-central-1 | 0.328 |  |
| eu-central-2 | 0.338 |  |
| eu-north-1 | 0.377 |  |
| eu-south-1 | 0.345 |  |
| eu-south-2 | 0.336 |  |
| eu-west-1 | 0.270 |  |
| eu-west-2 | 0.299 |  |
| eu-west-3 | 0.308 |  |
| il-central-1 | 0.443 |  |
| me-central-1 | 0.609 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.620 |  |
| mx-central-1 | 0.171 |  |
| sa-east-1 | 0.408 |  |
| sa-west-1 | 0.417 |  |
| us-east-1 | 0.075 | 5219 |
| us-east-2 | 0.091 | 1739 |
| us-gov-east-1 | 0.100 | 1982 |
| us-gov-west-1 | 0.189 | 254 |
| us-west-1 | 0.155 | 4240 |
| us-west-2 | 0.190 | 205 |

