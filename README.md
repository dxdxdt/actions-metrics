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
Updated: 2026-11-29T02:48:24.034093+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.703 |  |
| ap-east-1 | 0.542 |  |
| ap-east-2 | 0.498 |  |
| ap-northeast-1 | 0.405 |  |
| ap-northeast-2 | 0.481 |  |
| ap-northeast-3 | 0.423 |  |
| ap-south-1 | 0.667 |  |
| ap-south-2 | 0.702 |  |
| ap-southeast-1 | 0.604 |  |
| ap-southeast-2 | 0.523 |  |
| ap-southeast-3 | 0.645 |  |
| ap-southeast-4 | 0.586 |  |
| ap-southeast-5 | 0.621 |  |
| ap-southeast-6 | 0.548 |  |
| ap-southeast-7 | 0.684 |  |
| ca-central-1 | 0.124 | 18 |
| ca-west-1 | 0.147 |  |
| eu-central-1 | 0.351 |  |
| eu-central-2 | 0.367 |  |
| eu-north-1 | 0.382 |  |
| eu-south-1 | 0.377 |  |
| eu-south-2 | 0.361 |  |
| eu-west-1 | 0.299 |  |
| eu-west-2 | 0.322 |  |
| eu-west-3 | 0.334 |  |
| il-central-1 | 0.472 |  |
| me-central-1 | 0.623 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.668 |  |
| mx-central-1 | 0.168 |  |
| sa-east-1 | 0.444 |  |
| sa-west-1 | 0.453 |  |
| us-east-1 | 0.100 | 5197 |
| us-east-2 | 0.106 | 1731 |
| us-gov-east-1 | 0.100 | 1969 |
| us-gov-west-1 | 0.167 | 252 |
| us-west-1 | 0.127 | 4229 |
| us-west-2 | 0.170 | 200 |

