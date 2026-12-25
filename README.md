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
Updated: 2026-12-25T21:47:14.367920+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.709 |  |
| ap-east-1 | 0.538 |  |
| ap-east-2 | 0.487 |  |
| ap-northeast-1 | 0.402 |  |
| ap-northeast-2 | 0.482 |  |
| ap-northeast-3 | 0.418 |  |
| ap-south-1 | 0.679 |  |
| ap-south-2 | 0.710 |  |
| ap-southeast-1 | 0.594 |  |
| ap-southeast-2 | 0.516 |  |
| ap-southeast-3 | 0.635 |  |
| ap-southeast-4 | 0.562 |  |
| ap-southeast-5 | 0.606 |  |
| ap-southeast-6 | 0.599 |  |
| ap-southeast-7 | 0.669 |  |
| ca-central-1 | 0.137 | 18 |
| ca-west-1 | 0.165 |  |
| eu-central-1 | 0.359 |  |
| eu-central-2 | 0.386 |  |
| eu-north-1 | 0.398 |  |
| eu-south-1 | 0.382 |  |
| eu-south-2 | 0.377 |  |
| eu-west-1 | 0.300 |  |
| eu-west-2 | 0.324 |  |
| eu-west-3 | 0.345 |  |
| il-central-1 | 0.475 |  |
| me-central-1 | 0.635 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.677 |  |
| mx-central-1 | 0.137 |  |
| sa-east-1 | 0.459 |  |
| sa-west-1 | 0.453 |  |
| us-east-1 | 0.106 | 5221 |
| us-east-2 | 0.100 | 1741 |
| us-gov-east-1 | 0.113 | 1982 |
| us-gov-west-1 | 0.154 | 255 |
| us-west-1 | 0.115 | 4245 |
| us-west-2 | 0.152 | 207 |

