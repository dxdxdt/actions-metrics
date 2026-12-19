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
Updated: 2026-12-19T09:46:54.665808+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.761 |  |
| ap-east-1 | 0.492 |  |
| ap-east-2 | 0.447 |  |
| ap-northeast-1 | 0.359 |  |
| ap-northeast-2 | 0.423 |  |
| ap-northeast-3 | 0.367 |  |
| ap-south-1 | 0.685 |  |
| ap-south-2 | 0.676 |  |
| ap-southeast-1 | 0.570 |  |
| ap-southeast-2 | 0.479 |  |
| ap-southeast-3 | 0.611 |  |
| ap-southeast-4 | 0.522 |  |
| ap-southeast-5 | 0.583 |  |
| ap-southeast-6 | 0.531 |  |
| ap-southeast-7 | 0.644 |  |
| ca-central-1 | 0.148 | 18 |
| ca-west-1 | 0.133 |  |
| eu-central-1 | 0.392 |  |
| eu-central-2 | 0.403 |  |
| eu-north-1 | 0.438 |  |
| eu-south-1 | 0.407 |  |
| eu-south-2 | 0.405 |  |
| eu-west-1 | 0.325 |  |
| eu-west-2 | 0.358 |  |
| eu-west-3 | 0.375 |  |
| il-central-1 | 0.514 |  |
| me-central-1 | 0.714 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.649 |  |
| mx-central-1 | 0.170 |  |
| sa-east-1 | 0.482 |  |
| sa-west-1 | 0.486 |  |
| us-east-1 | 0.135 | 5213 |
| us-east-2 | 0.119 | 1738 |
| us-gov-east-1 | 0.122 | 1979 |
| us-gov-west-1 | 0.084 | 253 |
| us-west-1 | 0.100 | 4236 |
| us-west-2 | 0.085 | 205 |

