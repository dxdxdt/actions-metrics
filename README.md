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
Updated: 2026-12-05T08:39:40.503423+00:00

| AWS Region | Avg Latency | Least |
| - | - | - |
| af-south-1 | 0.661 |  |
| ap-east-1 | 0.584 |  |
| ap-east-2 | 0.542 |  |
| ap-northeast-1 | 0.453 |  |
| ap-northeast-2 | 0.531 |  |
| ap-northeast-3 | 0.472 |  |
| ap-south-1 | 0.653 |  |
| ap-south-2 | 0.677 |  |
| ap-southeast-1 | 0.645 |  |
| ap-southeast-2 | 0.567 |  |
| ap-southeast-3 | 0.684 |  |
| ap-southeast-4 | 0.629 |  |
| ap-southeast-5 | 0.661 |  |
| ap-southeast-6 | 0.603 |  |
| ap-southeast-7 | 0.720 |  |
| ca-central-1 | 0.097 | 18 |
| ca-west-1 | 0.213 |  |
| eu-central-1 | 0.321 |  |
| eu-central-2 | 0.331 |  |
| eu-north-1 | 0.352 |  |
| eu-south-1 | 0.332 |  |
| eu-south-2 | 0.325 |  |
| eu-west-1 | 0.255 |  |
| eu-west-2 | 0.279 |  |
| eu-west-3 | 0.300 |  |
| il-central-1 | 0.433 |  |
| me-central-1 | 0.588 |  |
| me-south-1 | 0.791 |  |
| me-west-1 | 0.641 |  |
| mx-central-1 | 0.177 |  |
| sa-east-1 | 0.394 |  |
| sa-west-1 | 0.403 |  |
| us-east-1 | 0.056 | 5200 |
| us-east-2 | 0.073 | 1733 |
| us-gov-east-1 | 0.084 | 1972 |
| us-gov-west-1 | 0.206 | 252 |
| us-west-1 | 0.170 | 4232 |
| us-west-2 | 0.207 | 201 |

