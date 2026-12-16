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
Updated: 2026-12-16T17:42:42.042183+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.653 |  |
| ap-east-1 | 0.589 |  |
| ap-east-2 | 0.537 |  |
| ap-northeast-1 | 0.443 |  |
| ap-northeast-2 | 0.528 |  |
| ap-northeast-3 | 0.469 |  |
| ap-south-1 | 0.630 |  |
| ap-south-2 | 0.657 |  |
| ap-southeast-1 | 0.639 |  |
| ap-southeast-2 | 0.589 |  |
| ap-southeast-3 | 0.688 |  |
| ap-southeast-4 | 0.621 |  |
| ap-southeast-5 | 0.655 |  |
| ap-southeast-6 | 0.625 |  |
| ap-southeast-7 | 0.724 |  |
| ca-central-1 | 0.073 | 18 |
| ca-west-1 | 0.161 |  |
| eu-central-1 | 0.311 |  |
| eu-central-2 | 0.318 |  |
| eu-north-1 | 0.357 |  |
| eu-south-1 | 0.335 |  |
| eu-south-2 | 0.326 |  |
| eu-west-1 | 0.241 |  |
| eu-west-2 | 0.267 |  |
| eu-west-3 | 0.290 |  |
| il-central-1 | 0.426 |  |
| me-central-1 | 0.599 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.629 |  |
| mx-central-1 | 0.168 |  |
| sa-east-1 | 0.379 |  |
| sa-west-1 | 0.391 |  |
| us-east-1 | 0.041 | 5209 |
| us-east-2 | 0.061 | 1736 |
| us-gov-east-1 | 0.059 | 1978 |
| us-gov-west-1 | 0.193 | 252 |
| us-west-1 | 0.167 | 4236 |
| us-west-2 | 0.185 | 201 |

