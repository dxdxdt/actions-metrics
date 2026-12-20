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
Updated: 2026-12-20T22:02:24.449619+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.698 |  |
| ap-east-1 | 0.549 |  |
| ap-east-2 | 0.502 |  |
| ap-northeast-1 | 0.416 |  |
| ap-northeast-2 | 0.494 |  |
| ap-northeast-3 | 0.433 |  |
| ap-south-1 | 0.666 |  |
| ap-south-2 | 0.675 |  |
| ap-southeast-1 | 0.606 |  |
| ap-southeast-2 | 0.534 |  |
| ap-southeast-3 | 0.653 |  |
| ap-southeast-4 | 0.586 |  |
| ap-southeast-5 | 0.618 |  |
| ap-southeast-6 | 0.556 |  |
| ap-southeast-7 | 0.679 |  |
| ca-central-1 | 0.116 | 18 |
| ca-west-1 | 0.153 |  |
| eu-central-1 | 0.357 |  |
| eu-central-2 | 0.370 |  |
| eu-north-1 | 0.384 |  |
| eu-south-1 | 0.370 |  |
| eu-south-2 | 0.359 |  |
| eu-west-1 | 0.297 |  |
| eu-west-2 | 0.313 |  |
| eu-west-3 | 0.338 |  |
| il-central-1 | 0.465 |  |
| me-central-1 | 0.635 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.661 |  |
| mx-central-1 | 0.177 |  |
| sa-east-1 | 0.432 |  |
| sa-west-1 | 0.450 |  |
| us-east-1 | 0.100 | 5216 |
| us-east-2 | 0.090 | 1739 |
| us-gov-east-1 | 0.087 | 1981 |
| us-gov-west-1 | 0.165 | 253 |
| us-west-1 | 0.125 | 4238 |
| us-west-2 | 0.162 | 205 |

