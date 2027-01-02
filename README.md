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
Updated: 2027-01-02T04:15:49.877118+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.746 |  |
| ap-east-1 | 0.500 |  |
| ap-east-2 | 0.441 |  |
| ap-northeast-1 | 0.353 |  |
| ap-northeast-2 | 0.440 |  |
| ap-northeast-3 | 0.377 |  |
| ap-south-1 | 0.681 |  |
| ap-south-2 | 0.655 |  |
| ap-southeast-1 | 0.550 |  |
| ap-southeast-2 | 0.493 |  |
| ap-southeast-3 | 0.592 |  |
| ap-southeast-4 | 0.520 |  |
| ap-southeast-5 | 0.567 |  |
| ap-southeast-6 | 0.625 |  |
| ap-southeast-7 | 0.626 |  |
| ca-central-1 | 0.180 | 19 |
| ca-west-1 | 0.191 |  |
| eu-central-1 | 0.398 |  |
| eu-central-2 | 0.412 |  |
| eu-north-1 | 0.435 |  |
| eu-south-1 | 0.418 |  |
| eu-south-2 | 0.409 |  |
| eu-west-1 | 0.338 |  |
| eu-west-2 | 0.366 |  |
| eu-west-3 | 0.379 |  |
| il-central-1 | 0.516 |  |
| me-central-1 | 0.683 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.734 |  |
| mx-central-1 | 0.176 |  |
| sa-east-1 | 0.477 |  |
| sa-west-1 | 0.486 |  |
| us-east-1 | 0.147 | 5233 |
| us-east-2 | 0.152 | 1744 |
| us-gov-east-1 | 0.167 | 1986 |
| us-gov-west-1 | 0.116 | 260 |
| us-west-1 | 0.096 | 4247 |
| us-west-2 | 0.117 | 207 |

