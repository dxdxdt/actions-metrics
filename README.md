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
Updated: 2027-01-01T01:03:31.838927+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.672 |  |
| ap-east-1 | 0.575 |  |
| ap-east-2 | 0.517 |  |
| ap-northeast-1 | 0.429 |  |
| ap-northeast-2 | 0.508 |  |
| ap-northeast-3 | 0.450 |  |
| ap-south-1 | 0.673 |  |
| ap-south-2 | 0.713 |  |
| ap-southeast-1 | 0.625 |  |
| ap-southeast-2 | 0.544 |  |
| ap-southeast-3 | 0.666 |  |
| ap-southeast-4 | 0.578 |  |
| ap-southeast-5 | 0.641 |  |
| ap-southeast-6 | 0.703 |  |
| ap-southeast-7 | 0.704 |  |
| ca-central-1 | 0.114 | 19 |
| ca-west-1 | 0.186 |  |
| eu-central-1 | 0.323 |  |
| eu-central-2 | 0.341 |  |
| eu-north-1 | 0.364 |  |
| eu-south-1 | 0.342 |  |
| eu-south-2 | 0.334 |  |
| eu-west-1 | 0.265 |  |
| eu-west-2 | 0.296 |  |
| eu-west-3 | 0.306 |  |
| il-central-1 | 0.449 |  |
| me-central-1 | 0.604 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.654 |  |
| mx-central-1 | 0.150 |  |
| sa-east-1 | 0.402 |  |
| sa-west-1 | 0.410 |  |
| us-east-1 | 0.074 | 5232 |
| us-east-2 | 0.101 | 1743 |
| us-gov-east-1 | 0.097 | 1986 |
| us-gov-west-1 | 0.196 | 259 |
| us-west-1 | 0.152 | 4246 |
| us-west-2 | 0.198 | 207 |

