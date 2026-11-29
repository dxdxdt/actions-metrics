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
Updated: 2026-11-29T19:45:34.987897+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.711 |  |
| ap-east-1 | 0.536 |  |
| ap-east-2 | 0.489 |  |
| ap-northeast-1 | 0.388 |  |
| ap-northeast-2 | 0.462 |  |
| ap-northeast-3 | 0.407 |  |
| ap-south-1 | 0.676 |  |
| ap-south-2 | 0.677 |  |
| ap-southeast-1 | 0.588 |  |
| ap-southeast-2 | 0.504 |  |
| ap-southeast-3 | 0.632 |  |
| ap-southeast-4 | 0.566 |  |
| ap-southeast-5 | 0.608 |  |
| ap-southeast-6 | 0.536 |  |
| ap-southeast-7 | 0.672 |  |
| ca-central-1 | 0.155 | 18 |
| ca-west-1 | 0.204 |  |
| eu-central-1 | 0.365 |  |
| eu-central-2 | 0.383 |  |
| eu-north-1 | 0.403 |  |
| eu-south-1 | 0.386 |  |
| eu-south-2 | 0.373 |  |
| eu-west-1 | 0.314 |  |
| eu-west-2 | 0.337 |  |
| eu-west-3 | 0.349 |  |
| il-central-1 | 0.490 |  |
| me-central-1 | 0.641 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.678 |  |
| mx-central-1 | 0.175 |  |
| sa-east-1 | 0.451 |  |
| sa-west-1 | 0.464 |  |
| us-east-1 | 0.117 | 5198 |
| us-east-2 | 0.146 | 1731 |
| us-gov-east-1 | 0.143 | 1969 |
| us-gov-west-1 | 0.162 | 252 |
| us-west-1 | 0.113 | 4230 |
| us-west-2 | 0.163 | 200 |

