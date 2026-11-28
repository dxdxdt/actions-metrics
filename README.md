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
Updated: 2026-11-28T21:58:26.296625+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.730 |  |
| ap-east-1 | 0.511 |  |
| ap-east-2 | 0.465 |  |
| ap-northeast-1 | 0.371 |  |
| ap-northeast-2 | 0.445 |  |
| ap-northeast-3 | 0.389 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.677 |  |
| ap-southeast-1 | 0.579 |  |
| ap-southeast-2 | 0.488 |  |
| ap-southeast-3 | 0.617 |  |
| ap-southeast-4 | 0.546 |  |
| ap-southeast-5 | 0.595 |  |
| ap-southeast-6 | 0.525 |  |
| ap-southeast-7 | 0.658 |  |
| ca-central-1 | 0.166 | 18 |
| ca-west-1 | 0.185 |  |
| eu-central-1 | 0.378 |  |
| eu-central-2 | 0.395 |  |
| eu-north-1 | 0.417 |  |
| eu-south-1 | 0.398 |  |
| eu-south-2 | 0.386 |  |
| eu-west-1 | 0.323 |  |
| eu-west-2 | 0.351 |  |
| eu-west-3 | 0.364 |  |
| il-central-1 | 0.502 |  |
| me-central-1 | 0.661 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.697 |  |
| mx-central-1 | 0.173 |  |
| sa-east-1 | 0.465 |  |
| sa-west-1 | 0.468 |  |
| us-east-1 | 0.132 | 5197 |
| us-east-2 | 0.148 | 1731 |
| us-gov-east-1 | 0.154 | 1968 |
| us-gov-west-1 | 0.139 | 252 |
| us-west-1 | 0.099 | 4229 |
| us-west-2 | 0.140 | 200 |

