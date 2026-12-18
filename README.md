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
Updated: 2026-12-18T19:24:08.366427+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.655 |  |
| ap-east-1 | 0.594 |  |
| ap-east-2 | 0.545 |  |
| ap-northeast-1 | 0.460 |  |
| ap-northeast-2 | 0.540 |  |
| ap-northeast-3 | 0.478 |  |
| ap-south-1 | 0.639 |  |
| ap-south-2 | 0.731 |  |
| ap-southeast-1 | 0.651 |  |
| ap-southeast-2 | 0.578 |  |
| ap-southeast-3 | 0.697 |  |
| ap-southeast-4 | 0.619 |  |
| ap-southeast-5 | 0.666 |  |
| ap-southeast-6 | 0.611 |  |
| ap-southeast-7 | 0.726 |  |
| ca-central-1 | 0.085 | 18 |
| ca-west-1 | 0.160 |  |
| eu-central-1 | 0.313 |  |
| eu-central-2 | 0.317 |  |
| eu-north-1 | 0.353 |  |
| eu-south-1 | 0.318 |  |
| eu-south-2 | 0.324 |  |
| eu-west-1 | 0.253 |  |
| eu-west-2 | 0.275 |  |
| eu-west-3 | 0.295 |  |
| il-central-1 | 0.429 |  |
| me-central-1 | 0.583 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.631 |  |
| mx-central-1 | 0.176 |  |
| sa-east-1 | 0.385 |  |
| sa-west-1 | 0.400 |  |
| us-east-1 | 0.051 | 5213 |
| us-east-2 | 0.058 | 1738 |
| us-gov-east-1 | 0.083 | 1978 |
| us-gov-west-1 | 0.217 | 252 |
| us-west-1 | 0.180 | 4236 |
| us-west-2 | 0.217 | 204 |

