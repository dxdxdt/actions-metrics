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
Updated: 2027-01-01T23:03:27.261404+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.733 |  |
| ap-east-1 | 0.511 |  |
| ap-east-2 | 0.458 |  |
| ap-northeast-1 | 0.370 |  |
| ap-northeast-2 | 0.468 |  |
| ap-northeast-3 | 0.394 |  |
| ap-south-1 | 0.650 |  |
| ap-south-2 | 0.646 |  |
| ap-southeast-1 | 0.566 |  |
| ap-southeast-2 | 0.531 |  |
| ap-southeast-3 | 0.610 |  |
| ap-southeast-4 | 0.557 |  |
| ap-southeast-5 | 0.585 |  |
| ap-southeast-6 | 0.631 |  |
| ap-southeast-7 | 0.641 |  |
| ca-central-1 | 0.152 | 19 |
| ca-west-1 | 0.166 |  |
| eu-central-1 | 0.387 |  |
| eu-central-2 | 0.391 |  |
| eu-north-1 | 0.425 |  |
| eu-south-1 | 0.397 |  |
| eu-south-2 | 0.402 |  |
| eu-west-1 | 0.314 |  |
| eu-west-2 | 0.344 |  |
| eu-west-3 | 0.358 |  |
| il-central-1 | 0.501 |  |
| me-central-1 | 0.671 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.722 |  |
| mx-central-1 | 0.186 |  |
| sa-east-1 | 0.463 |  |
| sa-west-1 | 0.478 |  |
| us-east-1 | 0.126 | 5233 |
| us-east-2 | 0.116 | 1744 |
| us-gov-east-1 | 0.134 | 1986 |
| us-gov-west-1 | 0.115 | 260 |
| us-west-1 | 0.127 | 4246 |
| us-west-2 | 0.117 | 207 |

