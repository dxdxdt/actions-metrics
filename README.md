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
Updated: 2026-12-22T08:16:35.453784+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.743 |  |
| ap-east-1 | 0.507 |  |
| ap-east-2 | 0.455 |  |
| ap-northeast-1 | 0.366 |  |
| ap-northeast-2 | 0.441 |  |
| ap-northeast-3 | 0.378 |  |
| ap-south-1 | 0.675 |  |
| ap-south-2 | 0.665 |  |
| ap-southeast-1 | 0.579 |  |
| ap-southeast-2 | 0.485 |  |
| ap-southeast-3 | 0.621 |  |
| ap-southeast-4 | 0.519 |  |
| ap-southeast-5 | 0.590 |  |
| ap-southeast-6 | 0.539 |  |
| ap-southeast-7 | 0.653 |  |
| ca-central-1 | 0.151 | 18 |
| ca-west-1 | 0.130 |  |
| eu-central-1 | 0.377 |  |
| eu-central-2 | 0.387 |  |
| eu-north-1 | 0.417 |  |
| eu-south-1 | 0.400 |  |
| eu-south-2 | 0.396 |  |
| eu-west-1 | 0.319 |  |
| eu-west-2 | 0.348 |  |
| eu-west-3 | 0.363 |  |
| il-central-1 | 0.503 |  |
| me-central-1 | 0.699 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.638 |  |
| mx-central-1 | 0.171 |  |
| sa-east-1 | 0.467 |  |
| sa-west-1 | 0.468 |  |
| us-east-1 | 0.135 | 5218 |
| us-east-2 | 0.124 | 1739 |
| us-gov-east-1 | 0.135 | 1981 |
| us-gov-west-1 | 0.104 | 254 |
| us-west-1 | 0.105 | 4240 |
| us-west-2 | 0.105 | 205 |

