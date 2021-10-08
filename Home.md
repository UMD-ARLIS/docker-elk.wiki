Welcome to the docker-elk wiki!

## Instructions for installation of Docker-Elk stack

1. Install [Docker Desktop](https://github.com/UMD-ARLIS/docker-elk/wiki/Docker-Desktop-for-Windows-Home-10)

2. Download docker-elk zip file from [security-tweaks](https://github.com/UMD-ARLIS/docker-elk/tree/security-tweaks) branch
    * https://github.com/UMD-ARLIS/docker-elk/archive/refs/heads/security-tweaks.zip

3. Expand the zip file.

4. Open a Powershell window and cd to the security-tweaks directory. Make sure that the docker-compose.yml is in that directory

5. Run the package with
`    docker-compose up -d`

6. Wait for it to come up and test with the following:
*     localhost:9200 - make sure Elasticsearch is up
*     localhost:5601 - Kibana

NOTE: Logstash is running on port 8700
