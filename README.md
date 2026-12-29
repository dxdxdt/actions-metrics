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
Updated: 2026-12-29T19:28:04.068712+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.672 |  |
| ap-east-1 | 0.577 |  |
| ap-east-2 | 0.530 |  |
| ap-northeast-1 | 0.443 |  |
| ap-northeast-2 | 0.520 |  |
| ap-northeast-3 | 0.460 |  |
| ap-south-1 | 0.707 |  |
| ap-south-2 | 0.720 |  |
| ap-southeast-1 | 0.633 |  |
| ap-southeast-2 | 0.560 |  |
| ap-southeast-3 | 0.675 |  |
| ap-southeast-4 | 0.607 |  |
| ap-southeast-5 | 0.646 |  |
| ap-southeast-6 | 0.635 |  |
| ap-southeast-7 | 0.712 |  |
| ca-central-1 | 0.090 | 19 |
| ca-west-1 | 0.153 |  |
| eu-central-1 | 0.322 |  |
| eu-central-2 | 0.333 |  |
| eu-north-1 | 0.361 |  |
| eu-south-1 | 0.328 |  |
| eu-south-2 | 0.326 |  |
| eu-west-1 | 0.265 |  |
| eu-west-2 | 0.289 |  |
| eu-west-3 | 0.309 |  |
| il-central-1 | 0.447 |  |
| me-central-1 | 0.611 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.643 |  |
| mx-central-1 | 0.164 |  |
| sa-east-1 | 0.406 |  |
| sa-west-1 | 0.419 |  |
| us-east-1 | 0.071 | 5226 |
| us-east-2 | 0.065 | 1743 |
| us-gov-east-1 | 0.067 | 1985 |
| us-gov-west-1 | 0.199 | 259 |
| us-west-1 | 0.156 | 4245 |
| us-west-2 | 0.200 | 207 |

