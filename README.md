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
Updated: 2026-12-12T19:08:31.817544+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.683 |  |
| ap-east-1 | 0.556 |  |
| ap-east-2 | 0.508 |  |
| ap-northeast-1 | 0.422 |  |
| ap-northeast-2 | 0.500 |  |
| ap-northeast-3 | 0.444 |  |
| ap-south-1 | 0.678 |  |
| ap-south-2 | 0.734 |  |
| ap-southeast-1 | 0.611 |  |
| ap-southeast-2 | 0.539 |  |
| ap-southeast-3 | 0.659 |  |
| ap-southeast-4 | 0.603 |  |
| ap-southeast-5 | 0.629 |  |
| ap-southeast-6 | 0.562 |  |
| ap-southeast-7 | 0.691 |  |
| ca-central-1 | 0.111 | 18 |
| ca-west-1 | 0.138 |  |
| eu-central-1 | 0.351 |  |
| eu-central-2 | 0.365 |  |
| eu-north-1 | 0.377 |  |
| eu-south-1 | 0.357 |  |
| eu-south-2 | 0.367 |  |
| eu-west-1 | 0.286 |  |
| eu-west-2 | 0.319 |  |
| eu-west-3 | 0.330 |  |
| il-central-1 | 0.463 |  |
| me-central-1 | 0.615 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.660 |  |
| mx-central-1 | 0.142 |  |
| sa-east-1 | 0.427 |  |
| sa-west-1 | 0.430 |  |
| us-east-1 | 0.086 | 5205 |
| us-east-2 | 0.089 | 1734 |
| us-gov-east-1 | 0.077 | 1978 |
| us-gov-west-1 | 0.179 | 252 |
| us-west-1 | 0.135 | 4236 |
| us-west-2 | 0.178 | 201 |

