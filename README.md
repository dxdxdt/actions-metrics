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
Updated: 2026-12-21T01:44:54.378590+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.666 |  |
| ap-east-1 | 0.583 |  |
| ap-east-2 | 0.536 |  |
| ap-northeast-1 | 0.450 |  |
| ap-northeast-2 | 0.533 |  |
| ap-northeast-3 | 0.468 |  |
| ap-south-1 | 0.645 |  |
| ap-south-2 | 0.663 |  |
| ap-southeast-1 | 0.639 |  |
| ap-southeast-2 | 0.568 |  |
| ap-southeast-3 | 0.686 |  |
| ap-southeast-4 | 0.615 |  |
| ap-southeast-5 | 0.653 |  |
| ap-southeast-6 | 0.599 |  |
| ap-southeast-7 | 0.714 |  |
| ca-central-1 | 0.088 | 18 |
| ca-west-1 | 0.157 |  |
| eu-central-1 | 0.320 |  |
| eu-central-2 | 0.332 |  |
| eu-north-1 | 0.349 |  |
| eu-south-1 | 0.333 |  |
| eu-south-2 | 0.324 |  |
| eu-west-1 | 0.255 |  |
| eu-west-2 | 0.280 |  |
| eu-west-3 | 0.299 |  |
| il-central-1 | 0.425 |  |
| me-central-1 | 0.604 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.639 |  |
| mx-central-1 | 0.180 |  |
| sa-east-1 | 0.393 |  |
| sa-west-1 | 0.409 |  |
| us-east-1 | 0.060 | 5217 |
| us-east-2 | 0.078 | 1739 |
| us-gov-east-1 | 0.075 | 1981 |
| us-gov-west-1 | 0.202 | 253 |
| us-west-1 | 0.166 | 4238 |
| us-west-2 | 0.201 | 205 |

