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
Updated: 2026-12-17T21:39:48.903010+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.734 |  |
| ap-east-1 | 0.515 |  |
| ap-east-2 | 0.470 |  |
| ap-northeast-1 | 0.381 |  |
| ap-northeast-2 | 0.453 |  |
| ap-northeast-3 | 0.398 |  |
| ap-south-1 | 0.682 |  |
| ap-south-2 | 0.669 |  |
| ap-southeast-1 | 0.579 |  |
| ap-southeast-2 | 0.512 |  |
| ap-southeast-3 | 0.622 |  |
| ap-southeast-4 | 0.564 |  |
| ap-southeast-5 | 0.595 |  |
| ap-southeast-6 | 0.538 |  |
| ap-southeast-7 | 0.655 |  |
| ca-central-1 | 0.140 | 18 |
| ca-west-1 | 0.123 |  |
| eu-central-1 | 0.383 |  |
| eu-central-2 | 0.393 |  |
| eu-north-1 | 0.418 |  |
| eu-south-1 | 0.403 |  |
| eu-south-2 | 0.408 |  |
| eu-west-1 | 0.324 |  |
| eu-west-2 | 0.347 |  |
| eu-west-3 | 0.368 |  |
| il-central-1 | 0.507 |  |
| me-central-1 | 0.661 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.693 |  |
| mx-central-1 | 0.175 |  |
| sa-east-1 | 0.466 |  |
| sa-west-1 | 0.486 |  |
| us-east-1 | 0.122 | 5210 |
| us-east-2 | 0.106 | 1737 |
| us-gov-east-1 | 0.116 | 1978 |
| us-gov-west-1 | 0.123 | 252 |
| us-west-1 | 0.124 | 4236 |
| us-west-2 | 0.127 | 204 |

