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
Updated: 2026-12-22T01:07:50.208763+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.674 |  |
| ap-east-1 | 0.575 |  |
| ap-east-2 | 0.516 |  |
| ap-northeast-1 | 0.428 |  |
| ap-northeast-2 | 0.507 |  |
| ap-northeast-3 | 0.448 |  |
| ap-south-1 | 0.647 |  |
| ap-south-2 | 0.677 |  |
| ap-southeast-1 | 0.626 |  |
| ap-southeast-2 | 0.540 |  |
| ap-southeast-3 | 0.670 |  |
| ap-southeast-4 | 0.579 |  |
| ap-southeast-5 | 0.637 |  |
| ap-southeast-6 | 0.584 |  |
| ap-southeast-7 | 0.705 |  |
| ca-central-1 | 0.116 | 18 |
| ca-west-1 | 0.189 |  |
| eu-central-1 | 0.328 |  |
| eu-central-2 | 0.337 |  |
| eu-north-1 | 0.364 |  |
| eu-south-1 | 0.344 |  |
| eu-south-2 | 0.339 |  |
| eu-west-1 | 0.274 |  |
| eu-west-2 | 0.298 |  |
| eu-west-3 | 0.312 |  |
| il-central-1 | 0.448 |  |
| me-central-1 | 0.609 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.639 |  |
| mx-central-1 | 0.171 |  |
| sa-east-1 | 0.406 |  |
| sa-west-1 | 0.418 |  |
| us-east-1 | 0.079 | 5218 |
| us-east-2 | 0.098 | 1739 |
| us-gov-east-1 | 0.108 | 1981 |
| us-gov-west-1 | 0.194 | 253 |
| us-west-1 | 0.147 | 4240 |
| us-west-2 | 0.196 | 205 |

