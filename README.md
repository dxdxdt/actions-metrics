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
Updated: 2026-12-19T19:27:27.223029+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.738 |  |
| ap-east-1 | 0.512 |  |
| ap-east-2 | 0.468 |  |
| ap-northeast-1 | 0.378 |  |
| ap-northeast-2 | 0.454 |  |
| ap-northeast-3 | 0.396 |  |
| ap-south-1 | 0.746 |  |
| ap-south-2 | 0.736 |  |
| ap-southeast-1 | 0.575 |  |
| ap-southeast-2 | 0.500 |  |
| ap-southeast-3 | 0.615 |  |
| ap-southeast-4 | 0.544 |  |
| ap-southeast-5 | 0.587 |  |
| ap-southeast-6 | 0.540 |  |
| ap-southeast-7 | 0.653 |  |
| ca-central-1 | 0.146 | 18 |
| ca-west-1 | 0.188 |  |
| eu-central-1 | 0.387 |  |
| eu-central-2 | 0.398 |  |
| eu-north-1 | 0.410 |  |
| eu-south-1 | 0.396 |  |
| eu-south-2 | 0.390 |  |
| eu-west-1 | 0.322 |  |
| eu-west-2 | 0.350 |  |
| eu-west-3 | 0.361 |  |
| il-central-1 | 0.504 |  |
| me-central-1 | 0.696 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.697 |  |
| mx-central-1 | 0.151 |  |
| sa-east-1 | 0.481 |  |
| sa-west-1 | 0.482 |  |
| us-east-1 | 0.132 | 5213 |
| us-east-2 | 0.120 | 1738 |
| us-gov-east-1 | 0.118 | 1980 |
| us-gov-west-1 | 0.129 | 253 |
| us-west-1 | 0.103 | 4237 |
| us-west-2 | 0.129 | 205 |

