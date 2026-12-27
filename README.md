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
Updated: 2026-12-27T10:52:26.630074+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.677 |  |
| ap-east-1 | 0.574 |  |
| ap-east-2 | 0.518 |  |
| ap-northeast-1 | 0.429 |  |
| ap-northeast-2 | 0.502 |  |
| ap-northeast-3 | 0.446 |  |
| ap-south-1 | 0.645 |  |
| ap-south-2 | 0.675 |  |
| ap-southeast-1 | 0.629 |  |
| ap-southeast-2 | 0.546 |  |
| ap-southeast-3 | 0.671 |  |
| ap-southeast-4 | 0.587 |  |
| ap-southeast-5 | 0.641 |  |
| ap-southeast-6 | 0.675 |  |
| ap-southeast-7 | 0.707 |  |
| ca-central-1 | 0.100 | 18 |
| ca-west-1 | 0.146 |  |
| eu-central-1 | 0.325 |  |
| eu-central-2 | 0.341 |  |
| eu-north-1 | 0.369 |  |
| eu-south-1 | 0.345 |  |
| eu-south-2 | 0.342 |  |
| eu-west-1 | 0.260 |  |
| eu-west-2 | 0.295 |  |
| eu-west-3 | 0.306 |  |
| il-central-1 | 0.461 |  |
| me-central-1 | 0.605 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.631 |  |
| mx-central-1 | 0.167 |  |
| sa-east-1 | 0.413 |  |
| sa-west-1 | 0.416 |  |
| us-east-1 | 0.067 | 5223 |
| us-east-2 | 0.090 | 1741 |
| us-gov-east-1 | 0.086 | 1984 |
| us-gov-west-1 | 0.187 | 258 |
| us-west-1 | 0.155 | 4245 |
| us-west-2 | 0.185 | 207 |

