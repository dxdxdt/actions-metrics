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
Updated: 2026-12-17T04:01:41.575587+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.732 |  |
| ap-east-1 | 0.514 |  |
| ap-east-2 | 0.465 |  |
| ap-northeast-1 | 0.371 |  |
| ap-northeast-2 | 0.444 |  |
| ap-northeast-3 | 0.385 |  |
| ap-south-1 | 0.663 |  |
| ap-south-2 | 0.661 |  |
| ap-southeast-1 | 0.584 |  |
| ap-southeast-2 | 0.501 |  |
| ap-southeast-3 | 0.627 |  |
| ap-southeast-4 | 0.537 |  |
| ap-southeast-5 | 0.601 |  |
| ap-southeast-6 | 0.553 |  |
| ap-southeast-7 | 0.663 |  |
| ca-central-1 | 0.139 | 18 |
| ca-west-1 | 0.123 |  |
| eu-central-1 | 0.372 |  |
| eu-central-2 | 0.378 |  |
| eu-north-1 | 0.409 |  |
| eu-south-1 | 0.395 |  |
| eu-south-2 | 0.390 |  |
| eu-west-1 | 0.328 |  |
| eu-west-2 | 0.339 |  |
| eu-west-3 | 0.351 |  |
| il-central-1 | 0.496 |  |
| me-central-1 | 0.689 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.715 |  |
| mx-central-1 | 0.165 |  |
| sa-east-1 | 0.457 |  |
| sa-west-1 | 0.518 |  |
| us-east-1 | 0.124 | 5210 |
| us-east-2 | 0.112 | 1736 |
| us-gov-east-1 | 0.114 | 1978 |
| us-gov-west-1 | 0.109 | 252 |
| us-west-1 | 0.115 | 4236 |
| us-west-2 | 0.106 | 202 |

