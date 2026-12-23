---
title: Payment Service
linkTitle: Payment
aliases: [paymentservice]
cSpell:ignore: enduser ofrep
---

This service is responsible to process credit card payments for orders. It will
return an error if the credit card is invalid or the payment cannot be
processed.

[Payment service source](https://github.com/open-telemetry/opentelemetry-demo/blob/main/src/payment/)

## Zero-code instrumentation

This Node.js based service makes use of the OpenTelemetry Node.js Zero-code
Instrumentation. The `@opentelemetry/auto-instrumentations-node` package and the
OpenTelemetry SDK packages are regular dependencies of the service, and the
instrumentation is set up by requiring the
`@opentelemetry/auto-instrumentations-node/register` module at startup. Export
endpoints, resource attributes, and service name are automatically set based on
environment variables. When running the service locally, the `package.json`
start script requires the module:

```json
"scripts": {
  "start": "node --require @opentelemetry/auto-instrumentations-node/register index.js"
}
```

The container image requires the module in its `CMD` instead:

```dockerfile
CMD ["--require", "@opentelemetry/auto-instrumentations-node/register", "index.js"]
```

Requiring the module in `CMD` rather than through `NODE_OPTIONS` means only the
service process loads the SDK. Other Node.js processes in the container, such as
the Docker Compose health check, start without it.

In Docker Compose, the following environment variables configure the service to
export traces, metrics, and logs to the OpenTelemetry Collector using OTLP/HTTP
with protobuf. `OTEL_EXPORTER_OTLP_ENDPOINT` takes its value from the `.env`
file, which points it at the Collector's OTLP/HTTP port.

```yaml
environment:
  - OTEL_EXPORTER_OTLP_ENDPOINT
  - OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
  - OTEL_SERVICE_NAME=payment
```

## Traces

### Add attributes to auto-instrumented spans

Within the execution of auto-instrumented code you can get current span from
context.

```javascript
const span = opentelemetry.trace.getActiveSpan();
```

Adding attributes to a span is accomplished using `setAttributes` on the span
object. In the `chargeServiceHandler` function in `index.js` an attribute is
added to the span as an anonymous object (map) for the attribute key/values
pair.

```javascript
span?.setAttributes({
  'demo.payment.amount': (
    Number(amount.units) +
    amount.nanos / 1000000000
  ).toFixed(2),
});
```

### Create new spans

New spans can be created and started using `Tracer.startSpan("spanName")`. The
`charge` function in `charge.js` creates a `charge` span with a tracer obtained
from the `@opentelemetry/api` package, and ends it once the charge completes or
fails.

```javascript
const tracer = trace.getTracer('payment');

module.exports.charge = async (request) => {
  const span = tracer.startSpan('charge');

  try {
    // ...
  } finally {
    span.end();
  }
};
```

### Span Exceptions and status

You can use the span object's `recordException` function to create a span event
with the full stack trace of a handled error. When recording an exception also
be sure to set the span's status accordingly. The `error.type` attribute is also
set, using the `ATTR_ERROR_TYPE` constant from the
`@opentelemetry/semantic-conventions` package. You can see this in the `charge`
function in `charge.js`.

```javascript
span.recordException(err);
span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
span.setAttribute(ATTR_ERROR_TYPE, err.name || 'Error');
```

The `chargeServiceHandler` function in `index.js` also sets the error status and
the `error.type` attribute on the active auto-instrumented span.

## Metrics

### Creating Meters and Instruments

Meters can be created using the `@opentelemetry/api` package. You can create
meters as seen below, and then use the created meter to create instruments.

```javascript
const { metrics } = require('@opentelemetry/api');

const meter = metrics.getMeter('payment');
const transactionsCounter = meter.createCounter('demo.payment.transactions', {
  unit: '{transaction}',
});
```

Meters and Instruments are supposed to stick around. This means you should get a
Meter or an Instrument once, and then re-use it as needed, if possible.

The counter is incremented for each completed transaction, with the currency
code as an attribute.

```javascript
transactionsCounter.add(1, { 'demo.payment.currency': currencyCode });
```

## Logs

The service logs with `pino`, configured in `logger.js` to use the
`pino-opentelemetry-transport` transport. Log records are exported through two
processors: a batch processor that sends them to the OpenTelemetry Collector
over OTLP, and a simple processor that writes them to the console. Because no
protocol is set for the OTLP exporter, it follows the `OTEL_EXPORTER_OTLP_*`
environment variables, and logs are exported over OTLP/HTTP in Docker Compose.

```javascript
const transport = pino.transport({
  target: 'pino-opentelemetry-transport',
  options: {
    logRecordProcessorOptions: [
      {
        recordProcessorType: 'batch',
      },
      {
        recordProcessorType: 'simple',
        exporterOptions: { protocol: 'console' },
      },
    ],
    loggerName: 'payment-logger',
    serviceVersion: '1.0.0',
  },
});
```

## Feature flags

The service reads the `paymentFailure` and `emitRawPii`
[feature flags](../../feature-flags/) through the OpenFeature SDK. The
`FLAGD_PROTOCOL` environment variable selects how the service connects to flagd:
the flagd gRPC provider (`grpc`, the default) or the OFREP provider (`ofrep`),
which connects to the URL in `OFREP_ENDPOINT`.

## Baggage

OpenTelemetry Baggage is leveraged in this service to check if the request is
synthetic (from the load generator). Synthetic requests are marked with the
`user_agent.synthetic.type` span attribute and will not be charged, which is
indicated with the `demo.payment.charged` span attribute. The `charge.js` file
which does the actual payment processing, has logic to check the baggage.

```javascript
const baggage = propagation.getBaggage(context.active());
const syntheticRequest =
  baggage?.getEntry('synthetic_request')?.value === 'true';

if (syntheticRequest) {
  span.setAttribute('user_agent.synthetic.type', 'test');
}

// ...

// Do not charge synthetic requests.
if (syntheticRequest) {
  span.setAttribute('demo.payment.charged', false);
} else {
  span.setAttribute('demo.payment.charged', true);
}
```

If the baggage contains an `enduser.id` entry, its value is also added to the
span as the `enduser.id` attribute.

```javascript
const enduserId = baggage?.getEntry('enduser.id')?.value;
if (enduserId) {
  span.setAttribute('enduser.id', enduserId);
}
```
