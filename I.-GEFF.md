## Overview

GEFF lets you deploy AWS API Gateways and supporting infrastructure once, and write Snowflake External Functions to model access to RPC endpoints over an extensible set of "call" drivers. The responses of the RPC may either be returned to Snowflake, or stored in backend stores defined by "write" drivers.

## Security Guarantees

### Domain Restriction

For RPC's that are authenticated, GEFF drivers require the domain and mechanism of authentication to be stored with the secret and respected by the call driver. That means when you store a secret intended to be sent in an Authorization header to slack.com over HTTPS, you can be sure that it will not be sent elsewhere.

## Logging

...

## Metrics

...