​The generic lambda function is divided into multiple endpoints supported by following driver:
​

## https (​[full docs](https://github.com/Snowflake-Labs/geff/wiki/Driver:-https))

The [https driver](https://github.com/Snowflake-Labs/geff/blob/main/lambda_src/drivers/process_https.py) encapsulates requests to REST APIs via HTTP over TLS.

### Example: Okta

~~~sql
CREATE SECURE EXTERNAL FUNCTION okta_api(path STRING, params STRING)
  RETURNS VARIANT
  RETURNS NULL ON NULL INPUT
  VOLATILE
  COMMENT='okta_api: (path STRING) -> response'
  API_INTEGRATION=SECENG_AUDITOR
  HEADERS=(
    'base-url' = 'https://api.okta.com'
    'url'      = '{0}'
    'params'   = '{1}'
    'auth'     = '{"host":"api.okta.com", "authorization":"SSWS <token>"}'
  )
  AS 'https://a1b2c3d4.execute-api.region-1.amazonaws.com/prod/https'
;
~~~

### Example: GitHub

For example, to ​make authenticated requests to [the GitHub REST API](https://docs.github.com/en/rest?apiVersion=2022-11-28), you can [create a secure external function](https://docs.snowflake.com/en/sql-reference/sql/create-external-function) with —

~~~sql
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
~~~

### Audience pinning

When the HTTP driver uses an authentication credential, the `host` key is required to pin the intended audience and prevent it being disclosed another service.

Additionally, there is a guarantee that the secret will only be used to authenticate by the mechanism it declares, so the GitHub API token will be used only in the `auth` header and can't be published to a GitHub gist.

Pinning is required when on the https auth parameter, i.e. —

~~~sql
-- will not work
'auth' = '{"authorization":"SSWS <token>"}'

-- will work
'auth' = '{"authorization": "SSWS <token>", "host": "api.okta.com"}'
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
| `destination-uri` | `str` | It is an filesystem style path within an s3 bucket. Ex. `s3://my-bucket/my/prefix/path` |
| `destination-metadata` | `str` | similar to `results-path` in that it picks out what to return to the Snowflake EF invoker, except it is unaffected by `destination-uri` |
​
## XML RPC

| EF Headers | Python Data types | Description |
| ------------- | ----------------- | ------------------------------------------------------------------------------------- |
| `url` | `str` | Represents the base url for the API or service without additional REST endpoint paths |
| `method_name` | `str` | The method that we want to call from the rpc client for the given URL. |
| `kwargs` | `dict` | Dictionary unpacked into keyword arguments using \*\* operator. |

Example usage of the _xml rpc driver_:

~~~sql
CREATE SECURE EXTERNAL FUNCTION pypi_list_packages()
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
COMMENT='https://warehouse.pypa.io/api-reference/xml-rpc.html'
API_INTEGRATION=MY_API_INTEGRATION
HEADERS=(
  'url'         = 'https://pypi.org/pypi'
  'method-name' = 'list_packages'
)
AS 'https://a1b2c3d4.execute-api.aws-region.amazonaws.com/prod/xml_rpc';
~~~

## boto3
​
| EF Headers | Python Data Types | Description |
| ------------- | ----------------- | ----------------------------------------------------------- |
| `client_name` | `str` | Service which your going to use |
| `method_name` | `str` | Requests to the service |
| `region` | `str` | AWS region |
| `kwargs` | `str` | Represents any additional keyword arguments to be passed to |

Example of the boto3 driver:
​
~~~sql
CREATE SECURE EXTERNAL FUNCTION list_s3_objects()
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
COMMENT='https://warehouse.pypa.io/api-reference/xml-rpc.html'
API_INTEGRATION=MY_API_INTEGRATION
HEADERS=(
  'client-name' = 's3'
  'method-name' = 'list_objects'
  'region'      = 'us-west-1'
  'Bucket'      = 'bucket-name'
)
AS 'https://a1b2c3d4.execute-api.aws-region.amazonaws.com/prod/boto3';
~~~

## smtp
​
| EF Headers | Python Data Types | Description |
| ----------------- | ----------------- | ------------------------------------------- |
| `user` | `str` | username for authentication |
| `password` | `str` | password for authentication |
| `recipient_email` | `str` | recipient email addresses |
| `text` | `str` | message body |
| `sender_email` | `str` | sender email address |
| `html` | `str` | html messege body |
| `subject` | `str` | email subject |
| `reply_to` | `str` | reply to email address |
| `cc` | `str` | cc email addresses |
| `bcc` | `str` | bcc email addresses |
| `host` | `str` | host name, default is set to smpt.gmail.com |
| `port` | `str` | port number, default is set to 587 |
| `use_ssl` | `bool` | default is set to True |
| `use_tls` | `bool` | default is set to True |

Example usage of the _smtp driver_:

~~~sql
CREATE SECURE EXTERNAL FUNCTION send_mail()
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
API_INTEGRATION = API_INTEGRATION_NAME
HEADERS=(
  'user'            = 'xxxx'
  'password'        = 'xxxx'
  'sender_email'    = 'user@gmail.com'
  'recipient_email' = 'someone_else@gmail.com'
  'text'            = 'This is an example message'
AS 'https://a1b2c3d4.execute-api.aws-region.amazonaws.com/prod/smtp';
~~~

​NOTE: If the `SMTP_HOST` isn't added to the `auth` dictionary, the SMTP driver errors out. This is to prevent the credentials from being shared with endpoints that they're not meant for.
​
~~~sql
# Wrong
{
  "SMTP_USERNAME": "smtp_username",
  "SMTP_PASSWORD": "smpt_password"
}

# Wrong
{
  "SMTP_USERNAME": "smtp_username",
  "SMTP_PASSWORD": "smpt_password",
  "HOST": "a.b.com"
}


# Right
{
  "SMTP_USERNAME": "smtp_username",
  "SMTP_PASSWORD": "smpt_password",
  "SMTP_HOST": "smtp.host.com"
}
~~~

## Google API
​
| EF Header | Python Data Type | Description |
| ------------------- | ----------------- | ------------------------------ |
| `service_name` | `str` | Name of services |
| `service_version` | `str` | Version of service |
| `resource_name` | `str` | Google Resource Name |
| `method` | `str` | Used get method |
| `params` | `str` | Query parameters passed |
| `service_account_info` | `str` | |
| `without_subject` | `bool` | |
| `scopes` | `str` | OAuth Scopes |
| `subject` | `str` | API Subject. |
| `authorized_user_info` | `str` | User Authorisation Information |

Example usage of the _google api client driver_:

```sql
CREATE SECURE EXTERNAL FUNCTION get_doc()
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
API_INTEGRATION = API_INTEGRATION_NAME
HEADERS=(
  'service_name'            = 'docs'
  'service_version'         = 'v1'
  'authorized_user_info'    = 'xxxx'
  'resource_name'           = 'document_name'
  'method'                  = 'get'
AS 'https://a1b2c3d4.execute-api.aws-region.amazonaws.com/prod/google';
```

## CloudWatch
​
| EF Headers | Python Data Types | Description |
| ------------ | ----------------- | ----------------------------------------------------- |
| `namespace` | `str` | Metrics group name |
| `name` | `str` | Metric name |
| `dimensions` | `str` | various dimension combinations within each namespace. |
| `value` | `str` | value |
| `unit` | `str` | unit |
| `timestamp` | `str` | timestamp |
| `region` | `str` | AWS region |

Example usage of the _cloudwatch driver_:

```sql
CREATE SECURE EXTERNAL FUNCTION CPUUtilization()
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
API_INTEGRATION=MY_API_INTEGRATION
HEADERS=(
  'name_space' = 'AWS/EC2'
  'dimensions' = '{
    "Name": "InstanceId",
    "Value": "i-1234567890abcdef0"
  }'
  'name'       = 'CPUUtilization'
AS 'https://a1b2c3d4.execute-api.aws-region.amazonaws.com/prod/cloudwatch_metric';
```

## Destination S3
​
| EF Headers | Python Data Types | Description |
| ------------- | ----------------- | -------------------------- |
| `destination` | `str` | s3 bucket id |
| `batch_id` | `str` | Any specific bucket object |
| `content` | `str` | Description of bucket |

Example usage of the _destination s3 driver_:

~~~sql
CREATE SECURE EXTERNAL FUNCTION pypi_list_packages()
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
API_INTEGRATION = API_INTEGRATION_NAME
HEADERS=(
  'destination'   =   's3://bucket_name'
  'batch_id'      =   'xxx'
  'content'       =  'This is an example'
AS 'https://a1b2c3d4.execute-api.aws-region.amazonaws.com/prod/destination_s3
';
~~~

**NOTE**: All the values for EF `HEADERS` need to be strings without any new line separators.
