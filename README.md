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
Updated: 2026-12-20T01:34:54.370539+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.694 |  |
| ap-east-1 | 0.557 |  |
| ap-east-2 | 0.508 |  |
| ap-northeast-1 | 0.423 |  |
| ap-northeast-2 | 0.496 |  |
| ap-northeast-3 | 0.437 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.703 |  |
| ap-southeast-1 | 0.614 |  |
| ap-southeast-2 | 0.536 |  |
| ap-southeast-3 | 0.654 |  |
| ap-southeast-4 | 0.585 |  |
| ap-southeast-5 | 0.628 |  |
| ap-southeast-6 | 0.566 |  |
| ap-southeast-7 | 0.692 |  |
| ca-central-1 | 0.108 | 18 |
| ca-west-1 | 0.158 |  |
| eu-central-1 | 0.347 |  |
| eu-central-2 | 0.350 |  |
| eu-north-1 | 0.379 |  |
| eu-south-1 | 0.366 |  |
| eu-south-2 | 0.355 |  |
| eu-west-1 | 0.288 |  |
| eu-west-2 | 0.308 |  |
| eu-west-3 | 0.321 |  |
| il-central-1 | 0.458 |  |
| me-central-1 | 0.634 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.663 |  |
| mx-central-1 | 0.154 |  |
| sa-east-1 | 0.433 |  |
| sa-west-1 | 0.453 |  |
| us-east-1 | 0.091 | 5214 |
| us-east-2 | 0.087 | 1739 |
| us-gov-east-1 | 0.091 | 1980 |
| us-gov-west-1 | 0.177 | 253 |
| us-west-1 | 0.136 | 4237 |
| us-west-2 | 0.179 | 205 |

