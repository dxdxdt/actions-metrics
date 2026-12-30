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
Updated: 2026-12-30T01:02:54.112603+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.651 |  |
| ap-east-1 | 0.597 |  |
| ap-east-2 | 0.551 |  |
| ap-northeast-1 | 0.464 |  |
| ap-northeast-2 | 0.542 |  |
| ap-northeast-3 | 0.483 |  |
| ap-south-1 | 0.658 |  |
| ap-south-2 | 0.681 |  |
| ap-southeast-1 | 0.655 |  |
| ap-southeast-2 | 0.580 |  |
| ap-southeast-3 | 0.697 |  |
| ap-southeast-4 | 0.619 |  |
| ap-southeast-5 | 0.667 |  |
| ap-southeast-6 | 0.700 |  |
| ap-southeast-7 | 0.729 |  |
| ca-central-1 | 0.077 | 19 |
| ca-west-1 | 0.158 |  |
| eu-central-1 | 0.301 |  |
| eu-central-2 | 0.312 |  |
| eu-north-1 | 0.339 |  |
| eu-south-1 | 0.321 |  |
| eu-south-2 | 0.314 |  |
| eu-west-1 | 0.243 |  |
| eu-west-2 | 0.268 |  |
| eu-west-3 | 0.286 |  |
| il-central-1 | 0.431 |  |
| me-central-1 | 0.587 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.613 |  |
| mx-central-1 | 0.172 |  |
| sa-east-1 | 0.379 |  |
| sa-west-1 | 0.401 |  |
| us-east-1 | 0.046 | 5227 |
| us-east-2 | 0.058 | 1743 |
| us-gov-east-1 | 0.067 | 1985 |
| us-gov-west-1 | 0.221 | 259 |
| us-west-1 | 0.182 | 4245 |
| us-west-2 | 0.220 | 207 |

