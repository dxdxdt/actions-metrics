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
Updated: 2027-01-01T09:04:47.858310+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.693 |  |
| ap-east-1 | 0.562 |  |
| ap-east-2 | 0.509 |  |
| ap-northeast-1 | 0.422 |  |
| ap-northeast-2 | 0.559 |  |
| ap-northeast-3 | 0.441 |  |
| ap-south-1 | 0.696 |  |
| ap-south-2 | 0.734 |  |
| ap-southeast-1 | 0.613 |  |
| ap-southeast-2 | 0.535 |  |
| ap-southeast-3 | 0.657 |  |
| ap-southeast-4 | 0.584 |  |
| ap-southeast-5 | 0.629 |  |
| ap-southeast-6 | 0.625 |  |
| ap-southeast-7 | 0.693 |  |
| ca-central-1 | 0.108 | 19 |
| ca-west-1 | 0.161 |  |
| eu-central-1 | 0.338 |  |
| eu-central-2 | 0.360 |  |
| eu-north-1 | 0.377 |  |
| eu-south-1 | 0.346 |  |
| eu-south-2 | 0.346 |  |
| eu-west-1 | 0.284 |  |
| eu-west-2 | 0.303 |  |
| eu-west-3 | 0.317 |  |
| il-central-1 | 0.458 |  |
| me-central-1 | 0.618 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.667 |  |
| mx-central-1 | 0.145 |  |
| sa-east-1 | 0.424 |  |
| sa-west-1 | 0.428 |  |
| us-east-1 | 0.080 | 5232 |
| us-east-2 | 0.084 | 1744 |
| us-gov-east-1 | 0.087 | 1986 |
| us-gov-west-1 | 0.181 | 259 |
| us-west-1 | 0.136 | 4246 |
| us-west-2 | 0.182 | 207 |

