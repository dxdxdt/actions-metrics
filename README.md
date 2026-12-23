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
Updated: 2026-12-23T08:06:27.340054+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.748 |  |
| ap-east-1 | 0.492 |  |
| ap-east-2 | 0.442 |  |
| ap-northeast-1 | 0.354 |  |
| ap-northeast-2 | 0.435 |  |
| ap-northeast-3 | 0.373 |  |
| ap-south-1 | 0.686 |  |
| ap-south-2 | 0.663 |  |
| ap-southeast-1 | 0.548 |  |
| ap-southeast-2 | 0.479 |  |
| ap-southeast-3 | 0.592 |  |
| ap-southeast-4 | 0.516 |  |
| ap-southeast-5 | 0.564 |  |
| ap-southeast-6 | 0.623 |  |
| ap-southeast-7 | 0.627 |  |
| ca-central-1 | 0.191 | 18 |
| ca-west-1 | 0.190 |  |
| eu-central-1 | 0.400 |  |
| eu-central-2 | 0.416 |  |
| eu-north-1 | 0.443 |  |
| eu-south-1 | 0.415 |  |
| eu-south-2 | 0.412 |  |
| eu-west-1 | 0.348 |  |
| eu-west-2 | 0.376 |  |
| eu-west-3 | 0.383 |  |
| il-central-1 | 0.521 |  |
| me-central-1 | 0.672 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.703 |  |
| mx-central-1 | 0.162 |  |
| sa-east-1 | 0.483 |  |
| sa-west-1 | 0.490 |  |
| us-east-1 | 0.157 | 5219 |
| us-east-2 | 0.162 | 1739 |
| us-gov-east-1 | 0.191 | 1982 |
| us-gov-west-1 | 0.117 | 254 |
| us-west-1 | 0.093 | 4241 |
| us-west-2 | 0.117 | 206 |

