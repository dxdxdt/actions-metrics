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
Updated: 2026-12-23T16:10:17.756156+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.689 |  |
| ap-east-1 | 0.543 |  |
| ap-east-2 | 0.484 |  |
| ap-northeast-1 | 0.403 |  |
| ap-northeast-2 | 0.480 |  |
| ap-northeast-3 | 0.426 |  |
| ap-south-1 | 0.625 |  |
| ap-south-2 | 0.630 |  |
| ap-southeast-1 | 0.610 |  |
| ap-southeast-2 | 0.542 |  |
| ap-southeast-3 | 0.634 |  |
| ap-southeast-4 | 0.572 |  |
| ap-southeast-5 | 0.616 |  |
| ap-southeast-6 | 0.647 |  |
| ap-southeast-7 | 0.677 |  |
| ca-central-1 | 0.123 | 18 |
| ca-west-1 | 0.177 |  |
| eu-central-1 | 0.342 |  |
| eu-central-2 | 0.349 |  |
| eu-north-1 | 0.393 |  |
| eu-south-1 | 0.364 |  |
| eu-south-2 | 0.355 |  |
| eu-west-1 | 0.277 |  |
| eu-west-2 | 0.306 |  |
| eu-west-3 | 0.321 |  |
| il-central-1 | 0.461 |  |
| me-central-1 | 0.629 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.663 |  |
| mx-central-1 | 0.171 |  |
| sa-east-1 | 0.416 |  |
| sa-west-1 | 0.439 |  |
| us-east-1 | 0.085 | 5220 |
| us-east-2 | 0.103 | 1739 |
| us-gov-east-1 | 0.115 | 1982 |
| us-gov-west-1 | 0.147 | 254 |
| us-west-1 | 0.139 | 4241 |
| us-west-2 | 0.146 | 206 |

