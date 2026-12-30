## For `10-azurite-azure-blob.provisioners.yaml`

Run [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite) locally with Docker Compose. The [sample Workload](../score.yaml) is the same one used by `score-k8s`. No Azure account is needed.

From the `azure-blob` directory, run:

```bash
score-compose init --no-sample --provisioners score-compose/10-azurite-azure-blob.provisioners.yaml
score-compose generate score.yaml
docker compose up -d
```

Each `azure-blob` resource gets a Blob service and a named data volume. The endpoint is reachable on the Compose network, not published to the host. The Workload receives five outputs:

- `connection_string` - use this with the Azure Blob SDK or `AZURE_STORAGE_CONNECTION_STRING`.
- `account_name` and `account_key` - Azurite's [public development account](https://learn.microsoft.com/azure/storage/common/storage-use-azurite#well-known-storage-account-and-key).
- `blob_endpoint` - `http://<service>:10000/devstoreaccount1`.
- `container` - the name from `params.container`, or a generated name if omitted. Azurite starts empty, so the client must create the container.

### Upload and download a blob

The sample uses BusyBox to print the connection string. To test it, temporarily override the image with the Azure CLI and run a one-off container on the same network. The CLI reads the connection string from the Workload's environment.

```bash
score-compose generate score.yaml --override-property containers.my-container.image=mcr.microsoft.com/azure-cli:2.94.1
docker compose run --rm --no-deps --entrypoint sh my-workload-my-container -ec '
  az storage container create --name "$AZURE_BLOB_CONTAINER" -o none
  echo "Hello from Score" > /tmp/input.txt
  az storage blob upload --container-name "$AZURE_BLOB_CONTAINER" --name hello.txt \
    --file /tmp/input.txt --overwrite --no-progress -o none
  az storage blob download --container-name "$AZURE_BLOB_CONTAINER" --name hello.txt \
    --file /tmp/output.txt --no-progress -o none
  cat /tmp/output.txt
'
```

The command prints `Hello from Score`. Run `score-compose generate score.yaml` to restore the sample image. Stop the project with `docker compose down`, or use `docker compose down -v` to also remove the stored blobs.
