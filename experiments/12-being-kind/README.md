# Using KIND to test the OpenTelemetry Helm chart

## Assumptions

You already have the following installed and working

- Kind and a cluster create
- kubectl
- helm

## Set up

```sh
# first time use
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts

# update: if it's been a while
helm repo update
```

## OpenTelemetry Collector Config

[otel-values.yaml](./otel-values.yaml)

```sh
# validate FIXME: broken
helm template render open-telemetry/opentelemetry-collector -f otel-values.yaml

# note to self: see "personal development" tab group on milton
```