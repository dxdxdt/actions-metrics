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
Updated: 2026-11-30T01:43:46.294076+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.709 |  |
| ap-east-1 | 0.540 |  |
| ap-east-2 | 0.495 |  |
| ap-northeast-1 | 0.400 |  |
| ap-northeast-2 | 0.478 |  |
| ap-northeast-3 | 0.419 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.714 |  |
| ap-southeast-1 | 0.595 |  |
| ap-southeast-2 | 0.518 |  |
| ap-southeast-3 | 0.641 |  |
| ap-southeast-4 | 0.581 |  |
| ap-southeast-5 | 0.613 |  |
| ap-southeast-6 | 0.540 |  |
| ap-southeast-7 | 0.677 |  |
| ca-central-1 | 0.130 | 18 |
| ca-west-1 | 0.170 |  |
| eu-central-1 | 0.360 |  |
| eu-central-2 | 0.377 |  |
| eu-north-1 | 0.394 |  |
| eu-south-1 | 0.380 |  |
| eu-south-2 | 0.372 |  |
| eu-west-1 | 0.309 |  |
| eu-west-2 | 0.338 |  |
| eu-west-3 | 0.353 |  |
| il-central-1 | 0.483 |  |
| me-central-1 | 0.631 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.667 |  |
| mx-central-1 | 0.156 |  |
| sa-east-1 | 0.457 |  |
| sa-west-1 | 0.459 |  |
| us-east-1 | 0.102 | 5198 |
| us-east-2 | 0.107 | 1732 |
| us-gov-east-1 | 0.113 | 1969 |
| us-gov-west-1 | 0.166 | 252 |
| us-west-1 | 0.118 | 4230 |
| us-west-2 | 0.165 | 200 |

