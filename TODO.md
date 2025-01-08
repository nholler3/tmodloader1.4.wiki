TO DO LIST:
- update rebuild-container.yml: check on the dockerhub to ensure the image repository is correct
- build automation for pulling image if there is a new one in docker hub, then take the container down and rebuild to update(redownlaod) all of the mods, then run the docker compose to rebuild the container
- correct the internal container paths in the volumes section of docker compose, either make them map down correctly or adjust the mappings to pull from the locations on host server that already exist so that no data is lost
- get PAT instead of password for logging into dockerhub from actions