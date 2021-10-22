# GEFF
​
## Overview
​
Generic External Function Framework (GEFF) is an extensible framework that is meant to be used as a _generic remote service_ in implementing a Snowflake External Function (EF). The GEFF implementation we will cover is extensible and written in Python and deployed in an AWS Lambda.

EFs powered by GEFF, allow SnowSQL code to interact with arbitrary endpoints over arbitrary protocols securely, abstracting advanced deployment options like async EF (> 30 secs) invocation used to land data results in S3.

Creation of a Snowflake EF/External Table (ET) breaks down into three parts:
Creating the cloud infrastructure resources
Creating the Snowflake Account level objects (API and Storage Integrations)
Creating the Snowflake DB level objects (EF, ET, Stage, Pipe, etc.)

In this Terraform module we automate (1) and (2) from above. We can automate (3) using Terraform, as well, but we use dbt for db-level objects and hence haven't cover them in the module. We create the following resources:
​
| Resource            | Provider  |
| ------------------- | --------- |
| IAM Roles           | AWS       |
| API Gateway         | AWS       |
| Lambda (GEFF API)   | AWS       |
| S3 Bucket           | AWS       |
| S3 Bucket Event     | AWS       |
| SNS Topic           | AWS       |
| Storage Integration | Snowflake |
| API Integration     | Snowflake |

It additionally provides a generic lambda that allows us to expose a generic external function that works for common ETLs using Snowflake.
​