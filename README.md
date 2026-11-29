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
Updated: 2026-11-29T11:17:05.020206+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.665 |  |
| ap-east-1 | 0.582 |  |
| ap-east-2 | 0.535 |  |
| ap-northeast-1 | 0.437 |  |
| ap-northeast-2 | 0.510 |  |
| ap-northeast-3 | 0.455 |  |
| ap-south-1 | 0.653 |  |
| ap-south-2 | 0.683 |  |
| ap-southeast-1 | 0.640 |  |
| ap-southeast-2 | 0.554 |  |
| ap-southeast-3 | 0.682 |  |
| ap-southeast-4 | 0.617 |  |
| ap-southeast-5 | 0.655 |  |
| ap-southeast-6 | 0.577 |  |
| ap-southeast-7 | 0.720 |  |
| ca-central-1 | 0.101 | 18 |
| ca-west-1 | 0.160 |  |
| eu-central-1 | 0.314 |  |
| eu-central-2 | 0.334 |  |
| eu-north-1 | 0.352 |  |
| eu-south-1 | 0.341 |  |
| eu-south-2 | 0.324 |  |
| eu-west-1 | 0.264 |  |
| eu-west-2 | 0.288 |  |
| eu-west-3 | 0.299 |  |
| il-central-1 | 0.442 |  |
| me-central-1 | 0.589 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.634 |  |
| mx-central-1 | 0.177 |  |
| sa-east-1 | 0.403 |  |
| sa-west-1 | 0.407 |  |
| us-east-1 | 0.064 | 5198 |
| us-east-2 | 0.093 | 1731 |
| us-gov-east-1 | 0.089 | 1969 |
| us-gov-west-1 | 0.207 | 252 |
| us-west-1 | 0.159 | 4229 |
| us-west-2 | 0.208 | 200 |

