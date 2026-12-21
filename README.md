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
Updated: 2026-12-21T08:10:58.820639+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.734 |  |
| ap-east-1 | 0.522 |  |
| ap-east-2 | 0.477 |  |
| ap-northeast-1 | 0.389 |  |
| ap-northeast-2 | 0.473 |  |
| ap-northeast-3 | 0.408 |  |
| ap-south-1 | 0.666 |  |
| ap-south-2 | 0.657 |  |
| ap-southeast-1 | 0.578 |  |
| ap-southeast-2 | 0.496 |  |
| ap-southeast-3 | 0.627 |  |
| ap-southeast-4 | 0.551 |  |
| ap-southeast-5 | 0.593 |  |
| ap-southeast-6 | 0.533 |  |
| ap-southeast-7 | 0.654 |  |
| ca-central-1 | 0.160 | 18 |
| ca-west-1 | 0.197 |  |
| eu-central-1 | 0.385 |  |
| eu-central-2 | 0.397 |  |
| eu-north-1 | 0.418 |  |
| eu-south-1 | 0.405 |  |
| eu-south-2 | 0.393 |  |
| eu-west-1 | 0.325 |  |
| eu-west-2 | 0.348 |  |
| eu-west-3 | 0.366 |  |
| il-central-1 | 0.493 |  |
| me-central-1 | 0.666 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.695 |  |
| mx-central-1 | 0.183 |  |
| sa-east-1 | 0.469 |  |
| sa-west-1 | 0.484 |  |
| us-east-1 | 0.135 | 5217 |
| us-east-2 | 0.128 | 1739 |
| us-gov-east-1 | 0.129 | 1981 |
| us-gov-west-1 | 0.136 | 253 |
| us-west-1 | 0.092 | 4239 |
| us-west-2 | 0.136 | 205 |

