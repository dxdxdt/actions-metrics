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
Updated: 2026-11-30T10:51:22.258252+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.712 |  |
| ap-east-1 | 0.542 |  |
| ap-east-2 | 0.500 |  |
| ap-northeast-1 | 0.406 |  |
| ap-northeast-2 | 0.484 |  |
| ap-northeast-3 | 0.426 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.730 |  |
| ap-southeast-1 | 0.599 |  |
| ap-southeast-2 | 0.524 |  |
| ap-southeast-3 | 0.641 |  |
| ap-southeast-4 | 0.587 |  |
| ap-southeast-5 | 0.615 |  |
| ap-southeast-6 | 0.550 |  |
| ap-southeast-7 | 0.679 |  |
| ca-central-1 | 0.126 | 18 |
| ca-west-1 | 0.149 |  |
| eu-central-1 | 0.364 |  |
| eu-central-2 | 0.370 |  |
| eu-north-1 | 0.396 |  |
| eu-south-1 | 0.380 |  |
| eu-south-2 | 0.367 |  |
| eu-west-1 | 0.303 |  |
| eu-west-2 | 0.332 |  |
| eu-west-3 | 0.346 |  |
| il-central-1 | 0.477 |  |
| me-central-1 | 0.625 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.659 |  |
| mx-central-1 | 0.161 |  |
| sa-east-1 | 0.447 |  |
| sa-west-1 | 0.465 |  |
| us-east-1 | 0.105 | 5198 |
| us-east-2 | 0.098 | 1732 |
| us-gov-east-1 | 0.100 | 1970 |
| us-gov-west-1 | 0.167 | 252 |
| us-west-1 | 0.121 | 4230 |
| us-west-2 | 0.166 | 200 |

