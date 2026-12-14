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
Updated: 2026-12-14T15:04:10.589603+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.681 |  |
| ap-east-1 | 0.571 |  |
| ap-east-2 | 0.527 |  |
| ap-northeast-1 | 0.438 |  |
| ap-northeast-2 | 0.510 |  |
| ap-northeast-3 | 0.455 |  |
| ap-south-1 | 0.661 |  |
| ap-south-2 | 0.706 |  |
| ap-southeast-1 | 0.625 |  |
| ap-southeast-2 | 0.552 |  |
| ap-southeast-3 | 0.682 |  |
| ap-southeast-4 | 0.615 |  |
| ap-southeast-5 | 0.643 |  |
| ap-southeast-6 | 0.579 |  |
| ap-southeast-7 | 0.706 |  |
| ca-central-1 | 0.099 | 18 |
| ca-west-1 | 0.124 |  |
| eu-central-1 | 0.337 |  |
| eu-central-2 | 0.359 |  |
| eu-north-1 | 0.382 |  |
| eu-south-1 | 0.349 |  |
| eu-south-2 | 0.358 |  |
| eu-west-1 | 0.280 |  |
| eu-west-2 | 0.306 |  |
| eu-west-3 | 0.318 |  |
| il-central-1 | 0.451 |  |
| me-central-1 | 0.627 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.659 |  |
| mx-central-1 | 0.167 |  |
| sa-east-1 | 0.406 |  |
| sa-west-1 | 0.419 |  |
| us-east-1 | 0.069 | 5207 |
| us-east-2 | 0.065 | 1735 |
| us-gov-east-1 | 0.073 | 1978 |
| us-gov-west-1 | 0.192 | 252 |
| us-west-1 | 0.150 | 4236 |
| us-west-2 | 0.194 | 201 |

