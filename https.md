The [https driver](https://github.com/Snowflake-Labs/geff/blob/main/lambda_src/drivers/process_https.py) encapsulates requests to REST APIs via HTTP over TLS.

### Example

For example, to ​make authenticated requests to [the GitHub REST API](https://docs.github.com/en/rest?apiVersion=2022-11-28), you can [create a secure external function](https://docs.snowflake.com/en/sql-reference/sql/create-external-function) with —

```sql
CREATE SECURE EXTERNAL FUNCTION github_api_get(path STRING)
  RETURNS VARIANT
  RETURNS NULL ON NULL INPUT
  VOLATILE
  API_INTEGRATION=SECENG_AUDITOR
  HEADERS=(
    'method'='get'
    'auth'='arn:aws:secretsmanager:us-west-2:123456789098:secret:prod/snowflake-automation/github-pat/gh-sa-seceng-auditor'
    'base-url'='https://api.github.com'
    'url'='{0}'
  )
  AS 'https://a1b2c3d4.execute-api.us-west-2.amazonaws.com/prod/https';
;
```

### Audience pinning

When the HTTP driver uses an authentication credential, the `host` key is required to pin the intended audience and prevent it being disclosed another service.

Additionally, there is a guarantee that the secret will only be used to authenticate by the mechanism it declares, so the GitHub API token will be used only in the `auth` header and can't be published to a GitHub gist.

Pinning is required when on the https auth parameter, i.e. —

~~~sql
-- will not work
'auth' = '{"authorization":"SSWS dummy-token"}'

-- will work
'auth' = '{"authorization": "SSWS dummy-token", "host": "api.okta.com"}'
~~~

### Secrets Management

While declaring an EF as `SECURE` controls secrets access via Snowflake RBAC by preventing roles with only a `USAGE` grant from recovering its parameters, it's possible to additionally store the secret in AWS Secrets Manager or encrypted via KMS and replace the paremeter value with an ARN or cipher text. The GEFF backend will resolve both with controls implemented via AWS IAM.

### Paramater Spec

We invoke the external function with the following optional parameters —

| EF Header | Python Data Type | Description |
| ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `base-url` | `str` | is prepended to `url` unless it already starts with `base-url` |
| `url` | `str` | is appended to `base-url`, unless it already starts with `base-url` |
| `method` | `str` | `GET`, `POST` are support methods at this time. |
| `headers` | `str` / `Dict` | are request headers supported by HTTP [here](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields). |
| `kwargs` | `str` / `Dict` | Represents any additional keyword arguments to be passed to |
| `auth` | `str` / `Dict` / `None` | pinned authentication headers, e.g. `{"host": "good.com", "bearer": "hunter2"}` can be KMS ciphertext or Secrets Manager ARN to avoid Snowflake being able to retrieve secret or send anywhere other than pinned host. Credentials can also be provided to GEFF via payload however if this is done then json cannot be passed, meaning that the request is an authentication only request.|
| `params` | `str` / `Dict` | query parameters passed to the |
| `verbose` | `bool` | defaults to `False`, if set to `True`, returns `{"headers": {...}, "body": ...}` in lieu of just the body |
| `cursor` | `str` | OpenAPI standard cursor and parameter it should be assigned to in order to load the next page and aggregate the results before the return. |
| `results-path` | `str` | If present, used to extract the results from a sub-path in the response. along with "cursor" or pagination headers, this allows for the construction of results by iterating over multi-page responses. <br/><br/> Additional functionality: <br/> 1. Prefixes: A prefix for non-JSON files being written in the `results-path` can be set, by adding it after the last `/` in the path. <br/> E.g. a `results-path` such as `foo/bar/foobar` will write the responses to `foo/bar/`, and the individual files will have `foobar` as the prefix.  <br/> <br/> 2. Parameters: <br/> - strftime [flags](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes): These can be added to the `results-path` to denote the date/time. Such as, a `%Y` in the path would get converted to the current year. E.g. `foo/bar/%Y-%m-%d/` will write the responses to `foo/bar/2022-11-10`. <br/> - hash: A `{hash}` in the `results-path` gets replaced by the sha256 hash of the response. <br/> - batch_id: A `{batch_id}` in the `results-path` gets replaced by the batch-id of the request. <br/> - row_index: A `{row_index}` in the `results-path` gets replaced by the row index of a request belonging to a particular batch. <br/><br/> NOTE: For JSON responses, `{batch_id}` and `{row_index}` are present by default in the filename.
| `destination-uri` | `str` | It is an filesystem style path within an s3 bucket. Ex. `s3://my-bucket/my/prefix/path`
