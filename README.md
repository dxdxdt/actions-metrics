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
Updated: 2026-12-18T01:07:10.872573+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.683 |  |
| ap-east-1 | 0.569 |  |
| ap-east-2 | 0.521 |  |
| ap-northeast-1 | 0.434 |  |
| ap-northeast-2 | 0.517 |  |
| ap-northeast-3 | 0.454 |  |
| ap-south-1 | 0.647 |  |
| ap-south-2 | 0.658 |  |
| ap-southeast-1 | 0.628 |  |
| ap-southeast-2 | 0.558 |  |
| ap-southeast-3 | 0.677 |  |
| ap-southeast-4 | 0.603 |  |
| ap-southeast-5 | 0.644 |  |
| ap-southeast-6 | 0.597 |  |
| ap-southeast-7 | 0.707 |  |
| ca-central-1 | 0.103 | 18 |
| ca-west-1 | 0.148 |  |
| eu-central-1 | 0.332 |  |
| eu-central-2 | 0.348 |  |
| eu-north-1 | 0.370 |  |
| eu-south-1 | 0.352 |  |
| eu-south-2 | 0.356 |  |
| eu-west-1 | 0.272 |  |
| eu-west-2 | 0.297 |  |
| eu-west-3 | 0.317 |  |
| il-central-1 | 0.451 |  |
| me-central-1 | 0.613 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.647 |  |
| mx-central-1 | 0.183 |  |
| sa-east-1 | 0.411 |  |
| sa-west-1 | 0.427 |  |
| us-east-1 | 0.071 | 5211 |
| us-east-2 | 0.078 | 1737 |
| us-gov-east-1 | 0.093 | 1978 |
| us-gov-west-1 | 0.190 | 252 |
| us-west-1 | 0.168 | 4236 |
| us-west-2 | 0.186 | 204 |

