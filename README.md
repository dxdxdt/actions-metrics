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
Updated: 2026-12-27T21:44:46.757600+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.720 |  |
| ap-east-1 | 0.528 |  |
| ap-east-2 | 0.481 |  |
| ap-northeast-1 | 0.391 |  |
| ap-northeast-2 | 0.468 |  |
| ap-northeast-3 | 0.409 |  |
| ap-south-1 | 0.665 |  |
| ap-south-2 | 0.682 |  |
| ap-southeast-1 | 0.583 |  |
| ap-southeast-2 | 0.519 |  |
| ap-southeast-3 | 0.626 |  |
| ap-southeast-4 | 0.570 |  |
| ap-southeast-5 | 0.597 |  |
| ap-southeast-6 | 0.597 |  |
| ap-southeast-7 | 0.661 |  |
| ca-central-1 | 0.132 | 18 |
| ca-west-1 | 0.149 |  |
| eu-central-1 | 0.378 |  |
| eu-central-2 | 0.391 |  |
| eu-north-1 | 0.407 |  |
| eu-south-1 | 0.380 |  |
| eu-south-2 | 0.381 |  |
| eu-west-1 | 0.312 |  |
| eu-west-2 | 0.345 |  |
| eu-west-3 | 0.355 |  |
| il-central-1 | 0.482 |  |
| me-central-1 | 0.637 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.680 |  |
| mx-central-1 | 0.177 |  |
| sa-east-1 | 0.462 |  |
| sa-west-1 | 0.475 |  |
| us-east-1 | 0.121 | 5223 |
| us-east-2 | 0.114 | 1742 |
| us-gov-east-1 | 0.131 | 1984 |
| us-gov-west-1 | 0.143 | 259 |
| us-west-1 | 0.123 | 4245 |
| us-west-2 | 0.145 | 207 |

