# Cloud

- **Provider and regions:** <name, regions, approved by the user on date>
- **Described with:** <OpenTofu, Terraform or other; folder>

## Place of storage

| Country of the people | Level (`data/data-protection`, *Storage inside the country*) | Provider, region, account | Permitted copies | Approved by the user on |
|---|---|---|---|---|

- **Pattern:** <one region | cells by region | first inside, copy outside>
- **Check of the real places:** <program, how often>

## Environments

| | Development | Testing | Production |
|---|---|---|---|
| Account | <name, without secret data> | <name> | <name> |
| Address | <address> | <address> | <address> |
| Deployment | <by hand, or automatic: permitted on date> | <by hand, or automatic: permitted on date> | After approval |
| Monthly cost limit | <amount> | <amount> | <amount> |
| Switched off | <times> | <times> | Never |

## Alerts against overuse

- **Receivers and ways:** <two people, two ways>
- **Daily limit:** <amount>
- **Last trial of all alerts:** <date, result>

| Alert | Environment | Value | Automatic reaction | Instructions |
|---|---|---|---|---|
| Quotas | All | 80 % | <none> | <link> |
| Unusual costs | All | <amount> | <none> | <link> |
| Cost limit | Development, testing | 100 % | New resources forbidden, running ones switched off | <link> |
| Cost limit | Production | 80 %, 100 % | <prepared steps> | <link> |

## Services

| Purpose | Service | Reason | Size in production |
|---|---|---|---|

## Publicly reachable

| Address or resource | Reason |
|---|---|

- **Permitted downtime and loss of data:** <time, time>
- **Observation after a deployment:** <time, limits for the automatic way back>
