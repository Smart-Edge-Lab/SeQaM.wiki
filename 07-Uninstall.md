# Uninstalling the Central Components

## 1. Destroying the Central Collector

Ensure you are in the `signoz/deploy` folder that you cloned and uninstall SigNoz Cluster

```bash
docker compose -f docker/clickhouse-setup/docker-compose.yaml down -v
```

## 2. Destroying the Core Components

Ensure you are in the platform folder that contains the folders you have copied after building.

Run the Destroy Script 
```bash 
docker compose down -v
```

Check Running Containers
```bash
docker ps
```

List Active Images
```bash
docker image ls
```

Delete Docker Images
```bash
docker rmi $(docker images | grep -E "seqam|edp" | awk '{print $3}')
```

Delete Configuration Folder
```bash
sudo rm -rf ~/.seqam_fh_dortmund_project_emulate
```

Remove Platform Folder
```bash
sudo rm -rf /path/to/<<platform_folder>>
```

# Uninstalling the Distributed & Network Components

Check Running Containers
```bash
docker ps
```

List Active Images
```bash
docker image ls
```

Delete Docker Images
```bash
docker rmi $(docker images | grep -E "seqam|edp" | awk '{print $3}')
```


