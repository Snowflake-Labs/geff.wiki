​The generic lambda function is divided into multiple endpoints supported by following driver:
​

## https (​[full docs](https://github.com/Snowflake-Labs/geff/wiki/Driver:-https))

Here’s an example invocation of the GEFF _https driver_:
​
```sql
CREATE SECURE EXTERNAL FUNCTION okta_api_connection(path STRING, params STRING)
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
MAX_BATCH_ROWS=1
COMMENT='okta_api_connection: (path STRING) -> response'
API_INTEGRATION=MY_API_INTEGRATION
HEADERS=(
  'base-url' = 'https://api.okta.com'
  'url'      = '{0}'
  'params'   = '{1}'
  'auth'     = '{"host":"api.okta.com", "authorization":"SSWS <token>"}'
)
AS 'https://a1b2c3d4.execute-api.dummy-region-1.amazonaws.com/prod/https';
```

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
