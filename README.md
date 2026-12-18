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
Updated: 2026-12-18T23:15:50.020779+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.740 |  |
| ap-east-1 | 0.516 |  |
| ap-east-2 | 0.470 |  |
| ap-northeast-1 | 0.383 |  |
| ap-northeast-2 | 0.447 |  |
| ap-northeast-3 | 0.392 |  |
| ap-south-1 | 0.671 |  |
| ap-south-2 | 0.704 |  |
| ap-southeast-1 | 0.590 |  |
| ap-southeast-2 | 0.504 |  |
| ap-southeast-3 | 0.633 |  |
| ap-southeast-4 | 0.539 |  |
| ap-southeast-5 | 0.604 |  |
| ap-southeast-6 | 0.554 |  |
| ap-southeast-7 | 0.664 |  |
| ca-central-1 | 0.137 | 18 |
| ca-west-1 | 0.117 |  |
| eu-central-1 | 0.376 |  |
| eu-central-2 | 0.377 |  |
| eu-north-1 | 0.412 |  |
| eu-south-1 | 0.389 |  |
| eu-south-2 | 0.387 |  |
| eu-west-1 | 0.306 |  |
| eu-west-2 | 0.334 |  |
| eu-west-3 | 0.354 |  |
| il-central-1 | 0.495 |  |
| me-central-1 | 0.682 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.639 |  |
| mx-central-1 | 0.174 |  |
| sa-east-1 | 0.456 |  |
| sa-west-1 | 0.460 |  |
| us-east-1 | 0.115 | 5213 |
| us-east-2 | 0.104 | 1738 |
| us-gov-east-1 | 0.122 | 1978 |
| us-gov-west-1 | 0.116 | 252 |
| us-west-1 | 0.122 | 4236 |
| us-west-2 | 0.115 | 205 |

