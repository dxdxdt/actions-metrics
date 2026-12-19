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
Updated: 2026-12-19T03:18:20.834100+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.712 |  |
| ap-east-1 | 0.547 |  |
| ap-east-2 | 0.500 |  |
| ap-northeast-1 | 0.414 |  |
| ap-northeast-2 | 0.489 |  |
| ap-northeast-3 | 0.428 |  |
| ap-south-1 | 0.665 |  |
| ap-south-2 | 0.693 |  |
| ap-southeast-1 | 0.611 |  |
| ap-southeast-2 | 0.529 |  |
| ap-southeast-3 | 0.653 |  |
| ap-southeast-4 | 0.579 |  |
| ap-southeast-5 | 0.624 |  |
| ap-southeast-6 | 0.565 |  |
| ap-southeast-7 | 0.686 |  |
| ca-central-1 | 0.109 | 18 |
| ca-west-1 | 0.112 |  |
| eu-central-1 | 0.348 |  |
| eu-central-2 | 0.359 |  |
| eu-north-1 | 0.405 |  |
| eu-south-1 | 0.357 |  |
| eu-south-2 | 0.358 |  |
| eu-west-1 | 0.290 |  |
| eu-west-2 | 0.319 |  |
| eu-west-3 | 0.333 |  |
| il-central-1 | 0.471 |  |
| me-central-1 | 0.641 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.651 |  |
| mx-central-1 | 0.169 |  |
| sa-east-1 | 0.431 |  |
| sa-west-1 | 0.451 |  |
| us-east-1 | 0.090 | 5213 |
| us-east-2 | 0.086 | 1738 |
| us-gov-east-1 | 0.093 | 1979 |
| us-gov-west-1 | 0.154 | 252 |
| us-west-1 | 0.135 | 4236 |
| us-west-2 | 0.157 | 205 |

