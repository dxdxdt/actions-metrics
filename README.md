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
Updated: 2026-12-17T11:22:17.036093+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.772 |  |
| ap-east-1 | 0.476 |  |
| ap-east-2 | 0.430 |  |
| ap-northeast-1 | 0.337 |  |
| ap-northeast-2 | 0.399 |  |
| ap-northeast-3 | 0.346 |  |
| ap-south-1 | 0.683 |  |
| ap-south-2 | 0.657 |  |
| ap-southeast-1 | 0.557 |  |
| ap-southeast-2 | 0.466 |  |
| ap-southeast-3 | 0.599 |  |
| ap-southeast-4 | 0.498 |  |
| ap-southeast-5 | 0.571 |  |
| ap-southeast-6 | 0.524 |  |
| ap-southeast-7 | 0.635 |  |
| ca-central-1 | 0.164 | 18 |
| ca-west-1 | 0.098 |  |
| eu-central-1 | 0.402 |  |
| eu-central-2 | 0.405 |  |
| eu-north-1 | 0.440 |  |
| eu-south-1 | 0.429 |  |
| eu-south-2 | 0.421 |  |
| eu-west-1 | 0.344 |  |
| eu-west-2 | 0.368 |  |
| eu-west-3 | 0.382 |  |
| il-central-1 | 0.524 |  |
| me-central-1 | 0.736 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.752 |  |
| mx-central-1 | 0.168 |  |
| sa-east-1 | 0.492 |  |
| sa-west-1 | 0.520 |  |
| us-east-1 | 0.150 | 5210 |
| us-east-2 | 0.132 | 1736 |
| us-gov-east-1 | 0.131 | 1978 |
| us-gov-west-1 | 0.062 | 252 |
| us-west-1 | 0.088 | 4236 |
| us-west-2 | 0.059 | 203 |

