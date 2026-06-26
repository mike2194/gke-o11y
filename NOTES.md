




# Create service account
```sh
gcloud iam service-accounts create otel-gmp-collector \
  --display-name="OpenTelemetry GMP Collector" \
  --project=my-project
```

# Grant Monitoring Metric Writer role
```sh
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:otel-gmp-collector@my-project.iam.gserviceaccount.com" \
  --role="roles/monitoring.metricWriter"
  #--role="roles/serviceusage.serviceUsageConsumer"
```

# Create and download key
```sh
gcloud iam service-accounts keys create gmp-key.json \
  --iam-account=otel-gmp-collector@my-project.iam.gserviceaccount.com
```


# Enable Managed OTel
```sh
gcloud beta container clusters update provable-cloud-cluster \
  --project=${GCP_PROJECT_ID} \
  --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS \
  --location=us-west1
```



```sh
gcloud beta container clusters update stage-cluster --project=$GCP_PROJECT_ID --location=us-west2 --enable-managed-prometheus
gcloud container clusters update CLUSTER_NAME \
    --location=COMPUTE_LOCATION \
    --enable-managed-prometheus \
    --monitoring=SYSTEM,CADVISOR,KUBELET
```



