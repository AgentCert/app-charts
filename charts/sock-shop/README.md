# Sock Shop Helm Chart

From the `app-charts` directory, install the chart into the `sock-shop` namespace:

```bash
helm upgrade --install sock-shop ./charts/sock-shop --namespace sock-shop --create-namespace
```

The chart does not deploy a load generator. Run a separate load workload if your
scenario needs steady traffic.
