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
Updated: 2026-12-29T11:53:36.222987+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.642 |  |
| ap-east-1 | 0.607 |  |
| ap-east-2 | 0.556 |  |
| ap-northeast-1 | 0.469 |  |
| ap-northeast-2 | 0.545 |  |
| ap-northeast-3 | 0.488 |  |
| ap-south-1 | 0.703 |  |
| ap-south-2 | 0.712 |  |
| ap-southeast-1 | 0.661 |  |
| ap-southeast-2 | 0.585 |  |
| ap-southeast-3 | 0.704 |  |
| ap-southeast-4 | 0.621 |  |
| ap-southeast-5 | 0.675 |  |
| ap-southeast-6 | 0.724 |  |
| ap-southeast-7 | 0.738 |  |
| ca-central-1 | 0.072 | 19 |
| ca-west-1 | 0.160 |  |
| eu-central-1 | 0.297 |  |
| eu-central-2 | 0.311 |  |
| eu-north-1 | 0.329 |  |
| eu-south-1 | 0.308 |  |
| eu-south-2 | 0.303 |  |
| eu-west-1 | 0.234 |  |
| eu-west-2 | 0.263 |  |
| eu-west-3 | 0.278 |  |
| il-central-1 | 0.417 |  |
| me-central-1 | 0.587 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.629 |  |
| mx-central-1 | 0.186 |  |
| sa-east-1 | 0.371 |  |
| sa-west-1 | 0.394 |  |
| us-east-1 | 0.039 | 5226 |
| us-east-2 | 0.061 | 1743 |
| us-gov-east-1 | 0.073 | 1984 |
| us-gov-west-1 | 0.230 | 259 |
| us-west-1 | 0.188 | 4245 |
| us-west-2 | 0.231 | 207 |

