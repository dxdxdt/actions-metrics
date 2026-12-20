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
Updated: 2026-12-20T07:25:57.160309+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.665 |  |
| ap-east-1 | 0.588 |  |
| ap-east-2 | 0.532 |  |
| ap-northeast-1 | 0.446 |  |
| ap-northeast-2 | 0.520 |  |
| ap-northeast-3 | 0.462 |  |
| ap-south-1 | 0.655 |  |
| ap-south-2 | 0.688 |  |
| ap-southeast-1 | 0.640 |  |
| ap-southeast-2 | 0.558 |  |
| ap-southeast-3 | 0.688 |  |
| ap-southeast-4 | 0.599 |  |
| ap-southeast-5 | 0.655 |  |
| ap-southeast-6 | 0.595 |  |
| ap-southeast-7 | 0.717 |  |
| ca-central-1 | 0.090 | 18 |
| ca-west-1 | 0.171 |  |
| eu-central-1 | 0.312 |  |
| eu-central-2 | 0.328 |  |
| eu-north-1 | 0.349 |  |
| eu-south-1 | 0.334 |  |
| eu-south-2 | 0.322 |  |
| eu-west-1 | 0.260 |  |
| eu-west-2 | 0.282 |  |
| eu-west-3 | 0.295 |  |
| il-central-1 | 0.428 |  |
| me-central-1 | 0.609 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.644 |  |
| mx-central-1 | 0.171 |  |
| sa-east-1 | 0.395 |  |
| sa-west-1 | 0.409 |  |
| us-east-1 | 0.059 | 5215 |
| us-east-2 | 0.081 | 1739 |
| us-gov-east-1 | 0.082 | 1980 |
| us-gov-west-1 | 0.209 | 253 |
| us-west-1 | 0.164 | 4237 |
| us-west-2 | 0.210 | 205 |

