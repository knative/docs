---
audience: developer
components:
  - eventing
function: reference
---

# Knative Eventing Metrics

!!! warning

    The metrics below have not been updated to reflect our migration from 
    OpenCensus to OpenTelemetry. We are in the process of updating them.

    These metrics may change as we flush out our migration from OpenCensus 
    to OpenTelemetry.

Administrators can view metrics for Knative Eventing components.

## Broker - Ingress

Use the following metrics to debug how broker ingress performs and what events are dispatched via the ingress component.

By aggregating the metrics over the http code, events can be separated into two classes, successful (2xx) and failed events (5xx).

| Metric Name | Description | Type | Tags | Unit | Status |
|:-|:-|:-|:-|:-|:-|
| event_count | Number of events received by a Broker | Counter | broker_name<br>event_type<br>namespace_name<br>response_code<br>response_code_class<br>unique_name | Dimensionless | Stable
| event_dispatch_latencies | The time spent dispatching an event to a Channel | Histogram | broker_name<br>event_type<br>namespace_name<br>response_code<br>response_code_class<br>unique_name | Milliseconds | Stable

## Broker - Filter

Use the following metrics to debug how broker filter performs and what events are dispatched via the filter component.
Also user can measure the latency of the actual filtering action on an event.
By aggregating the metrics over the http code, events can be separated into two classes, successful (2xx) and failed events (5xx).

| Metric Name | Description | Type | Tags | Unit | Status |
|:-|:-|:-|:-|:-|:-|
| event_count | Number of events received by a Broker | Counter | broker_name<br>container_name=<br>filter_type<br>namespace_name<br>response_code<br>response_code_class<br>trigger_name<br>unique_name | Dimensionless | Stable
| event_dispatch_latencies | The time spent dispatching an event to a Channel | Histogram | broker_name<br>container_name<br>filter_type<br>namespace_name<br>response_code<br>response_code_class<br>trigger_name<br>unique_name | Milliseconds | Stable
| event_processing_latencies | The time spent processing an event before it is dispatched to a Trigger subscriber | Histogram | broker_name<br>container_name<br>filter_type<br>namespace_name<br>trigger_name<br>unique_name | Milliseconds | Stable

## In-memory Dispatcher

In-memory channel can be evaluated via the following metrics.
By aggregating the metrics over the http code, events can be separated into two classes, successful (2xx) and failed events (5xx).

| Metric Name | Description | Type | Tags | Unit | Status |
|:-|:-|:-|:-|:-|:-|
| event_count | Number of events dispatched by the in-memory channel | Counter | container_name<br>event_type=<br>namespace_name=<br>response_code<br>response_code_class<br>unique_name | Dimensionless | Stable
| event_dispatch_latencies | The time spent dispatching an event from a in-memory Channel | Histogram | container_name<br>event_type<br>namespace_name=<br>response_code<br>response_code_class<br>unique_name | Milliseconds | Stable

## Eventing sources

Eventing sources are created by users who own the related system, so they can trigger applications with events.
Every source exposes by default a number of metrics to help user monitor events dispatched. Use the following metrics
to verify that events have been delivered from the source side, thus verifying that the source and any connection with the source work as expected.

The PingSource and ApiServerSource adapters record each HTTP send attempt, including retries, through OpenTelemetry HTTP client instrumentation.

| Metric Name | Description | Type | Attributes | Unit | Status |
|:-|:-|:-|:-|:-|:-|
| http.client.request.duration | Duration of an HTTP send attempt made by the source adapter | Histogram | kn.source.name<br>kn.source.namespace<br>cloudevents.type<br>server.address<br>http.request.method<br>http.response.status_code<br>url.scheme | Seconds | Stable |

The `kn.source.name` and `kn.source.namespace` attributes identify the source, and `cloudevents.type` identifies the event type. The old `name`, `namespace_name`, and `resource_group` labels are no longer used for these metrics.

In Prometheus, the duration histogram appears with names such as `http_client_request_duration_seconds_bucket`, and its attributes are exposed as labels including `kn_source_name`, `kn_source_namespace`, and `cloudevents_type`. The PingSource adapter serves its metrics on port `9092`.

--8<-- "observability-shared-metrics.md"
