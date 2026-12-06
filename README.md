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
Updated: 2026-12-06T05:01:48.669552+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.653 |  |
| ap-east-1 | 0.591 |  |
| ap-east-2 | 0.544 |  |
| ap-northeast-1 | 0.453 |  |
| ap-northeast-2 | 0.532 |  |
| ap-northeast-3 | 0.472 |  |
| ap-south-1 | 0.653 |  |
| ap-south-2 | 0.689 |  |
| ap-southeast-1 | 0.647 |  |
| ap-southeast-2 | 0.571 |  |
| ap-southeast-3 | 0.692 |  |
| ap-southeast-4 | 0.633 |  |
| ap-southeast-5 | 0.663 |  |
| ap-southeast-6 | 0.598 |  |
| ap-southeast-7 | 0.724 |  |
| ca-central-1 | 0.083 | 18 |
| ca-west-1 | 0.188 |  |
| eu-central-1 | 0.317 |  |
| eu-central-2 | 0.316 |  |
| eu-north-1 | 0.345 |  |
| eu-south-1 | 0.320 |  |
| eu-south-2 | 0.314 |  |
| eu-west-1 | 0.255 |  |
| eu-west-2 | 0.273 |  |
| eu-west-3 | 0.289 |  |
| il-central-1 | 0.421 |  |
| me-central-1 | 0.582 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.608 |  |
| mx-central-1 | 0.173 |  |
| sa-east-1 | 0.384 |  |
| sa-west-1 | 0.398 |  |
| us-east-1 | 0.054 | 5202 |
| us-east-2 | 0.073 | 1733 |
| us-gov-east-1 | 0.060 | 1973 |
| us-gov-west-1 | 0.214 | 252 |
| us-west-1 | 0.170 | 4232 |
| us-west-2 | 0.214 | 201 |

