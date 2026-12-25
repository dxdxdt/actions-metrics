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
Updated: 2026-12-25T08:48:14.672859+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.732 |  |
| ap-east-1 | 0.523 |  |
| ap-east-2 | 0.473 |  |
| ap-northeast-1 | 0.386 |  |
| ap-northeast-2 | 0.463 |  |
| ap-northeast-3 | 0.399 |  |
| ap-south-1 | 0.659 |  |
| ap-south-2 | 0.649 |  |
| ap-southeast-1 | 0.574 |  |
| ap-southeast-2 | 0.507 |  |
| ap-southeast-3 | 0.619 |  |
| ap-southeast-4 | 0.533 |  |
| ap-southeast-5 | 0.588 |  |
| ap-southeast-6 | 0.629 |  |
| ap-southeast-7 | 0.651 |  |
| ca-central-1 | 0.167 | 18 |
| ca-west-1 | 0.189 |  |
| eu-central-1 | 0.379 |  |
| eu-central-2 | 0.390 |  |
| eu-north-1 | 0.428 |  |
| eu-south-1 | 0.398 |  |
| eu-south-2 | 0.391 |  |
| eu-west-1 | 0.321 |  |
| eu-west-2 | 0.348 |  |
| eu-west-3 | 0.367 |  |
| il-central-1 | 0.502 |  |
| me-central-1 | 0.663 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.714 |  |
| mx-central-1 | 0.175 |  |
| sa-east-1 | 0.465 |  |
| sa-west-1 | 0.473 |  |
| us-east-1 | 0.128 | 5221 |
| us-east-2 | 0.141 | 1740 |
| us-gov-east-1 | 0.138 | 1982 |
| us-gov-west-1 | 0.126 | 255 |
| us-west-1 | 0.103 | 4244 |
| us-west-2 | 0.127 | 207 |

