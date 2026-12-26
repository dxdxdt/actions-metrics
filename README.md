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
Updated: 2026-12-26T19:50:39.961634+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.689 |  |
| ap-east-1 | 0.573 |  |
| ap-east-2 | 0.515 |  |
| ap-northeast-1 | 0.428 |  |
| ap-northeast-2 | 0.507 |  |
| ap-northeast-3 | 0.444 |  |
| ap-south-1 | 0.649 |  |
| ap-south-2 | 0.681 |  |
| ap-southeast-1 | 0.621 |  |
| ap-southeast-2 | 0.547 |  |
| ap-southeast-3 | 0.663 |  |
| ap-southeast-4 | 0.590 |  |
| ap-southeast-5 | 0.636 |  |
| ap-southeast-6 | 0.680 |  |
| ap-southeast-7 | 0.699 |  |
| ca-central-1 | 0.103 | 18 |
| ca-west-1 | 0.142 |  |
| eu-central-1 | 0.333 |  |
| eu-central-2 | 0.341 |  |
| eu-north-1 | 0.370 |  |
| eu-south-1 | 0.355 |  |
| eu-south-2 | 0.343 |  |
| eu-west-1 | 0.270 |  |
| eu-west-2 | 0.297 |  |
| eu-west-3 | 0.313 |  |
| il-central-1 | 0.451 |  |
| me-central-1 | 0.622 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.644 |  |
| mx-central-1 | 0.170 |  |
| sa-east-1 | 0.418 |  |
| sa-west-1 | 0.428 |  |
| us-east-1 | 0.077 | 5222 |
| us-east-2 | 0.081 | 1741 |
| us-gov-east-1 | 0.090 | 1983 |
| us-gov-west-1 | 0.178 | 257 |
| us-west-1 | 0.163 | 4245 |
| us-west-2 | 0.177 | 207 |

