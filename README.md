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
Updated: 2026-12-16T23:40:21.551535+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.655 |  |
| ap-east-1 | 0.591 |  |
| ap-east-2 | 0.534 |  |
| ap-northeast-1 | 0.442 |  |
| ap-northeast-2 | 0.534 |  |
| ap-northeast-3 | 0.464 |  |
| ap-south-1 | 0.622 |  |
| ap-south-2 | 0.670 |  |
| ap-southeast-1 | 0.639 |  |
| ap-southeast-2 | 0.572 |  |
| ap-southeast-3 | 0.684 |  |
| ap-southeast-4 | 0.617 |  |
| ap-southeast-5 | 0.659 |  |
| ap-southeast-6 | 0.611 |  |
| ap-southeast-7 | 0.723 |  |
| ca-central-1 | 0.088 | 18 |
| ca-west-1 | 0.170 |  |
| eu-central-1 | 0.308 |  |
| eu-central-2 | 0.323 |  |
| eu-north-1 | 0.354 |  |
| eu-south-1 | 0.333 |  |
| eu-south-2 | 0.332 |  |
| eu-west-1 | 0.249 |  |
| eu-west-2 | 0.281 |  |
| eu-west-3 | 0.293 |  |
| il-central-1 | 0.430 |  |
| me-central-1 | 0.599 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.640 |  |
| mx-central-1 | 0.158 |  |
| sa-east-1 | 0.382 |  |
| sa-west-1 | 0.388 |  |
| us-east-1 | 0.066 | 5210 |
| us-east-2 | 0.076 | 1736 |
| us-gov-east-1 | 0.075 | 1978 |
| us-gov-west-1 | 0.203 | 252 |
| us-west-1 | 0.166 | 4236 |
| us-west-2 | 0.198 | 201 |

