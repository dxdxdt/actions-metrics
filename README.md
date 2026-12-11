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
Updated: 2026-12-11T10:44:39.237049+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.682 |  |
| ap-east-1 | 0.559 |  |
| ap-east-2 | 0.507 |  |
| ap-northeast-1 | 0.424 |  |
| ap-northeast-2 | 0.504 |  |
| ap-northeast-3 | 0.442 |  |
| ap-south-1 | 0.690 |  |
| ap-south-2 | 0.718 |  |
| ap-southeast-1 | 0.617 |  |
| ap-southeast-2 | 0.534 |  |
| ap-southeast-3 | 0.667 |  |
| ap-southeast-4 | 0.594 |  |
| ap-southeast-5 | 0.631 |  |
| ap-southeast-6 | 0.578 |  |
| ap-southeast-7 | 0.693 |  |
| ca-central-1 | 0.127 | 18 |
| ca-west-1 | 0.193 |  |
| eu-central-1 | 0.340 |  |
| eu-central-2 | 0.356 |  |
| eu-north-1 | 0.386 |  |
| eu-south-1 | 0.357 |  |
| eu-south-2 | 0.343 |  |
| eu-west-1 | 0.288 |  |
| eu-west-2 | 0.311 |  |
| eu-west-3 | 0.322 |  |
| il-central-1 | 0.462 |  |
| me-central-1 | 0.620 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.669 |  |
| mx-central-1 | 0.149 |  |
| sa-east-1 | 0.417 |  |
| sa-west-1 | 0.424 |  |
| us-east-1 | 0.087 | 5205 |
| us-east-2 | 0.107 | 1734 |
| us-gov-east-1 | 0.107 | 1976 |
| us-gov-west-1 | 0.190 | 252 |
| us-west-1 | 0.142 | 4236 |
| us-west-2 | 0.189 | 201 |

