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
Updated: 2026-12-22T16:22:45.648118+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.719 |  |
| ap-east-1 | 0.528 |  |
| ap-east-2 | 0.478 |  |
| ap-northeast-1 | 0.389 |  |
| ap-northeast-2 | 0.466 |  |
| ap-northeast-3 | 0.406 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.684 |  |
| ap-southeast-1 | 0.591 |  |
| ap-southeast-2 | 0.507 |  |
| ap-southeast-3 | 0.636 |  |
| ap-southeast-4 | 0.556 |  |
| ap-southeast-5 | 0.605 |  |
| ap-southeast-6 | 0.542 |  |
| ap-southeast-7 | 0.669 |  |
| ca-central-1 | 0.132 | 18 |
| ca-west-1 | 0.129 |  |
| eu-central-1 | 0.371 |  |
| eu-central-2 | 0.372 |  |
| eu-north-1 | 0.416 |  |
| eu-south-1 | 0.391 |  |
| eu-south-2 | 0.385 |  |
| eu-west-1 | 0.315 |  |
| eu-west-2 | 0.336 |  |
| eu-west-3 | 0.350 |  |
| il-central-1 | 0.486 |  |
| me-central-1 | 0.654 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.649 |  |
| mx-central-1 | 0.154 |  |
| sa-east-1 | 0.456 |  |
| sa-west-1 | 0.471 |  |
| us-east-1 | 0.120 | 5218 |
| us-east-2 | 0.107 | 1739 |
| us-gov-east-1 | 0.110 | 1982 |
| us-gov-west-1 | 0.136 | 254 |
| us-west-1 | 0.114 | 4240 |
| us-west-2 | 0.137 | 205 |

