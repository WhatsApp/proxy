<!-- Copyright (c) Meta Platforms, Inc. and affiliates.

License found in the LICENSE file in the root directory
of this source tree. -->
# whatsapp-proxy-chart

Helm chart for running the [WhatsApp proxy](https://github.com/WhatsApp/proxy) on Kubernetes.

The chart deploys the `facebook/whatsapp_proxy` HAProxy image behind a Service. WhatsApp clients use this as a TCP proxy; the chat and media ports do not serve a website.

## Installing the chart

From the published Helm repository:

```console
helm repo add whatsapp-proxy https://whatsapp.github.io/proxy
helm repo update
helm install my-release whatsapp-proxy/whatsapp-proxy-chart
```

From a local clone:

```console
helm install my-release ./charts/whatsapp-proxy-chart
```

To uninstall:

```console
helm uninstall my-release
```

## Connecting WhatsApp

After the Service has an external address:

```console
kubectl get svc
```

In the WhatsApp app, set the proxy host to that address. With the default values:

| Purpose | Service port | Container port |
| --- | --- | --- |
| Chat (HTTPS) | 443 | 443 |
| Chat (HTTP) | 80 | 80 |
| Chat (XMPP) | 5222 | 5222 |
| Media | 587 | 587 |

HAProxy statistics and Prometheus metrics are **not** exposed on the public Service. They are available on the internal metrics Service at port `8199` (`/metrics` for OpenMetrics).

Ports `8080`, `8443`, `8222`, and `7777` expect a PROXY protocol header. Enable them only when a load balancer in front of the pods sends that header, by setting `service.http_proxy_port`, `service.https_proxy_port`, `service.jabber_proxy_port`, and `service.media_proxy_port`.

## Cloud overrides

Example values for managed Kubernetes services:

```console
# Amazon EKS
helm install my-release ./charts/whatsapp-proxy-chart -f ./charts/whatsapp-proxy-chart/deployments/overrides/values.eks.yaml

# Google Kubernetes Engine
helm install my-release ./charts/whatsapp-proxy-chart -f ./charts/whatsapp-proxy-chart/deployments/overrides/values.gke.yaml
```

See [deployments/README.md](./deployments/README.md) for cluster setup notes.

## Configuration

The following table lists the most commonly used values. See [values.yaml](./values.yaml) for the full set, including the templated HAProxy configuration.

| Key | Default | Description |
| --- | --- | --- |
| `replicaCount` | `10` | Number of proxy pods when autoscaling is disabled |
| `image.repository` | `facebook/whatsapp_proxy` | Container image repository |
| `image.tag` | `latest` | Container image tag |
| `service.type` | `LoadBalancer` | Kubernetes Service type |
| `service.https_port` | `443` | Public chat HTTPS port |
| `service.http_port` | `80` | Public chat HTTP port |
| `service.jabber_port` | `5222` | Public chat XMPP port |
| `service.media_port` | `587` | Public media port |
| `service.http_proxy_port` | unset | Optional HTTP port that requires PROXY protocol |
| `service.https_proxy_port` | unset | Optional HTTPS port that requires PROXY protocol |
| `service.jabber_proxy_port` | unset | Optional XMPP port that requires PROXY protocol |
| `service.media_proxy_port` | unset | Optional media port that requires PROXY protocol |
| `autoscaling.enabled` | `false` | Enable the HorizontalPodAutoscaler |
| `enableServiceMonitor` | `false` | Create a Prometheus Operator ServiceMonitor for the metrics Service |
| `extraInitContainers` | `[]` | Extra init containers rendered into the Deployment |
| `extraEnv` | `[]` | Extra environment variables for the HAProxy container |
| `extraVolumes` | `[]` | Extra volumes for the pod |
| `extraVolumeMounts` | `[]` | Extra volume mounts for the HAProxy container |
| `haproxyConfig` | chart default | HAProxy config rendered into a ConfigMap |

Specify each parameter using `--set key=value` or a values file:

```console
helm install my-release whatsapp-proxy/whatsapp-proxy-chart --set replicaCount=3
```
