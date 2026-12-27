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
Updated: 2026-12-27T17:13:44.061618+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.742 |  |
| ap-east-1 | 0.508 |  |
| ap-east-2 | 0.457 |  |
| ap-northeast-1 | 0.369 |  |
| ap-northeast-2 | 0.445 |  |
| ap-northeast-3 | 0.387 |  |
| ap-south-1 | 0.661 |  |
| ap-south-2 | 0.653 |  |
| ap-southeast-1 | 0.564 |  |
| ap-southeast-2 | 0.505 |  |
| ap-southeast-3 | 0.605 |  |
| ap-southeast-4 | 0.547 |  |
| ap-southeast-5 | 0.577 |  |
| ap-southeast-6 | 0.646 |  |
| ap-southeast-7 | 0.640 |  |
| ca-central-1 | 0.162 | 18 |
| ca-west-1 | 0.159 |  |
| eu-central-1 | 0.385 |  |
| eu-central-2 | 0.412 |  |
| eu-north-1 | 0.435 |  |
| eu-south-1 | 0.409 |  |
| eu-south-2 | 0.401 |  |
| eu-west-1 | 0.331 |  |
| eu-west-2 | 0.358 |  |
| eu-west-3 | 0.374 |  |
| il-central-1 | 0.508 |  |
| me-central-1 | 0.668 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.702 |  |
| mx-central-1 | 0.188 |  |
| sa-east-1 | 0.482 |  |
| sa-west-1 | 0.483 |  |
| us-east-1 | 0.135 | 5223 |
| us-east-2 | 0.143 | 1741 |
| us-gov-east-1 | 0.146 | 1984 |
| us-gov-west-1 | 0.119 | 259 |
| us-west-1 | 0.123 | 4245 |
| us-west-2 | 0.118 | 207 |

