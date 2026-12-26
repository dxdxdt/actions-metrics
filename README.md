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
Updated: 2026-12-26T01:57:24.961813+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.756 |  |
| ap-east-1 | 0.488 |  |
| ap-east-2 | 0.441 |  |
| ap-northeast-1 | 0.355 |  |
| ap-northeast-2 | 0.435 |  |
| ap-northeast-3 | 0.372 |  |
| ap-south-1 | 0.674 |  |
| ap-south-2 | 0.667 |  |
| ap-southeast-1 | 0.544 |  |
| ap-southeast-2 | 0.490 |  |
| ap-southeast-3 | 0.587 |  |
| ap-southeast-4 | 0.536 |  |
| ap-southeast-5 | 0.558 |  |
| ap-southeast-6 | 0.607 |  |
| ap-southeast-7 | 0.621 |  |
| ca-central-1 | 0.180 | 18 |
| ca-west-1 | 0.168 |  |
| eu-central-1 | 0.400 |  |
| eu-central-2 | 0.421 |  |
| eu-north-1 | 0.443 |  |
| eu-south-1 | 0.438 |  |
| eu-south-2 | 0.422 |  |
| eu-west-1 | 0.340 |  |
| eu-west-2 | 0.369 |  |
| eu-west-3 | 0.390 |  |
| il-central-1 | 0.523 |  |
| me-central-1 | 0.686 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.719 |  |
| mx-central-1 | 0.170 |  |
| sa-east-1 | 0.507 |  |
| sa-west-1 | 0.500 |  |
| us-east-1 | 0.154 | 5221 |
| us-east-2 | 0.150 | 1741 |
| us-gov-east-1 | 0.149 | 1982 |
| us-gov-west-1 | 0.102 | 256 |
| us-west-1 | 0.104 | 4245 |
| us-west-2 | 0.101 | 207 |

