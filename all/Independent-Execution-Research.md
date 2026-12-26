# Independent execution and interaction · design comparisons

Research for the [draft](HOPE-9999--Independent-Execution-and-Interaction.md),
26 December 2026. These observations come from documentation. None
represents a deployment, benchmark or provider certification.

## Should a local form need the implementation?

| Approach | Useful precedent | Experiment in Hug |
| --- | --- | --- |
| [Modal deployed functions](https://modal.com/docs/guide/trigger-deployed-functions) | Look up an application function by name and invoke it remotely. | Launch a native form from an empty directory. Name the destination as well as the operation. |
| [Ray tasks](https://docs.ray.io/en/latest/ray-core/tasks.html) | A remote submission yields a reference, separate from obtaining the result. | Keep submission and receipt distinct during disconnection. Defer distributed scheduling. |
| [Python XML-RPC](https://docs.python.org/3/library/xmlrpc.client.html) | A proxy exposes callable methods by name. | Restrict each launch to a reviewed operation. Never accept a Python attribute path from an input widget. |
| [gRPC reflection](https://grpc.io/docs/guides/reflection/) and [deadlines](https://grpc.io/docs/guides/deadlines/) | Programs can discover a service contract. Exposure needs review. Deadlines can follow a request across processes. | Authorize discovery and bound time available for downstream work. |
| [Cloudflare service bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/rpc/) | A Worker can call methods on another Worker through an explicit binding. | Make the selected service visible to the operator, including through a CLI call. |
| [OpenAPI](https://spec.openapis.org/oas/latest.html) and [JSON Schema annotations](https://json-schema.org/understanding-json-schema/reference/annotations) | HTTP interfaces can be described without source. A schema default can guide a form without filling a missing value during validation. | Preserve omission through conversion. Describe the selected binding and identify unsupported rules. |

Try a label-only edit, followed by a parameter rename. The former should
be possible on the client alone. The latter requires checking both ends
of the call. Test two deployments with the same name and signature but
different rates. A description comparison alone cannot choose between them.

## Which AWS boundary is needed first?

Use synchronous [Lambda Invoke](https://docs.aws.amazon.com/lambda/latest/api/API_Invoke.html)
with an explicitly qualified destination for a developer's private call.
Review permission to invoke separately from the role that runs the code.
A transport success can carry a function error. Check the executed
version and the application result before showing success. Published
[versions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-versions.html)
pin code and most configuration, while permissions and external state can
still change. Test both a changed version and a revoked grant.

[Lambda's invocation policy](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html)
and [SDK retries](https://docs.aws.amazon.com/boto3/latest/guide/retries.html)
are separate. For a single client attempt set `total_max_attempts` to 1
on the invocation client. Interrupt a reply after commit and count the
requests and writes. A one-attempt policy cannot resolve a lost receipt.

| Tool | Reusable idea | Decision to keep explicit |
| --- | --- | --- |
| [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local-invoke.html) | Exercise a packaged event in a local runtime container. | Distinguish emulation from verifying actual IAM, quotas and deployment. |
| [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-synth.html) | Synthesize a separate cloud assembly containing templates and assets. | Review both infrastructure changes and exact uploaded files. |
| [Chalice](https://aws.github.io/chalice/) | Combine Python routes with multiple deployment approaches. | Keep routing optional for direct calls. |
| [Lambda Powertools](https://docs.aws.amazon.com/powertools/python/latest/utilities/validation/) | Check input and output schemas independently. | Preserve the difference between a rejected input and a broken implementation promise. |
| [Zappa](https://github.com/zappa/Zappa) | Host existing Python web applications through Lambda and API Gateway. | Let ordinary functions remain usable without a web adapter. |
| [Serverless Framework](https://www.serverless.com/framework/docs/providers/aws/cli-reference/deploy-function) | Direct function updates can skip unchanged code and differ from a full stack deployment. | Account for configuration drift and keep infrastructure ownership clear. |
| [Vercel Functions](https://vercel.com/docs/functions) and [Cloud Run functions](https://cloud.google.com/run/docs/write-functions) | HTTP requests and event handlers make useful invocation boundaries. | Adding a trigger is an independent decision with its own audience and delivery policy. |

## Publishing to client applications

A [function URL](https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html)
is Internet reachable even when [IAM authentication](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)
restricts invocation. A local interface needs neither a function URL nor
a gateway. If independently publishing for mobile users, evaluate
[API Gateway HTTP and REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html).
HTTP APIs suit a smaller surface with a [JWT authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html).
REST APIs support private API endpoints and per-client throttling.
Include gateway requests and optional network infrastructure in the cost
review. A private integration alone says nothing about client reachability.

A [Lambda context](https://docs.aws.amazon.com/lambda/latest/dg/python-context.html)
can carry identity information in particular mobile integrations.
An ordinary invocation under a developer profile cannot establish that
one particular workshop member submitted an edit. Bind an authenticated
application principal, check current membership and record scope, and
prevent direct invocations from forging gateway identity fields.

## State and events

- [Lambda temporary storage](https://docs.aws.amazon.com/lambda/latest/dg/configuration-ephemeral-storage.html)
  belongs to an execution environment. Keep SQLite on the trusted server
  for the local exercise. For a shared log evaluate [DynamoDB conditional writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html)
  with a scoped key and expected revision. Check query order, consistency
  and transaction requirements before promising parity.
- For an existing SQL project, compare [RDS connection pooling](https://docs.aws.amazon.com/lambda/latest/dg/services-rds.html)
  and [Aurora Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)
  against the app's latency, transaction and operating budget. For a
  single explicitly selected object, [S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
  can check an ETag. That alone cannot enforce a multi-record transaction.
- [EventBridge Scheduler](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)
  and [SNS](https://docs.aws.amazon.com/lambda/latest/dg/with-sns.html)
  use asynchronous delivery. Review delivery retries and function failure
  handling separately. For [SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html),
  test partial batch responses and a repeated record after a lost receipt.
  Preserve ordering within the scope guaranteed by [DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html).
  For [S3 notifications](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html),
  keep output objects outside the triggering input prefix. Require review
  of permissions, duplicate effects, failure retention and cost before
  connecting any event source.
