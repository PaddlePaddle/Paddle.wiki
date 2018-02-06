## Continuous Integration

Continuous Integration (CI) is one of the formative concepts, driven by a need to regularly integrate new and changed code back into the master repository. Teams compile software, and run it through a series of tests in a production-identical development environment to ensure the success of the build.

[TeamCity](https://www.jetbrains.com/teamcity/?fromMenu) is a proprietary offering by [JetBrains](https://www.jetbrains.com/), which serve as CI tools that allow developers to integrate code branches during the development process and run a series of automated tests against them.

To reduce the burden of deploying and maintaining PaddlePaddle, we adopted a novel approach whereby we specifically built the latest PaddlePaddle image within TeamCity agent container, then run unit test based upon generated image.


### PaddlePaddle CI DashBoard

To login and monitor the status of tasks, simply click the following dashboard.

Current [CI DashBoard](https://paddleci.ngrok.io/)

You can login as a guest by clicking "Log in as guest".
For administrator login info, please ask in Paddle Hi Group.

#### View Build Log

1. Click on "Details" in the TeamCity build section.
[[images/ci_view_log_0.png]]

1. Login or click "Log in as guest".
1. You will be landed on the "Overview" tag, there are some truncated build log, that is **not** what we want:
[[images/ci_view_log_1.png]]
1. Click "Build Log". You can download the full log by clicking "Download full build log".
[[images/ci_view_log_2.png]]


#### Rebuild Pull Request

1. Visit https://paddleci.ngrok.io/ and login as admin (please ask from your colleague or in the Hi Group for the password)
1. Find the "PR_CI" section and click the "..." on right end (top right in the screenshot).
[[images/ci_rebuild_0.png]]
1. Select your PR branch (same as your PR number, "2133" in this example) and click "Run Build".
[[images/ci_rebuild_1.png]]

## Launch TeamCity CI System

### Launch TeamCity Server Instance

Official TeamCity Server [Docker Image](https://hub.docker.com/r/jetbrains/teamcity-server/)

We are using Postgres as the external database for teamcity. Before you launch teamcity, start a Postgres using following command:

```bash
docker run --name teamcity-db -p 5432:5432 -e POSTGRES_PASSWORD=XXXXXX -d postgres -c "synchronous_commit=off" -c 'shared_buffers=512MB' -c 'max_wal_size=1500MB' -c 'checkpoint_completion_target=0.9'
```
Then you will need to create a table named `teamcity` in this postgres instance.

Now, we are going to launch a TeamCity server on `172.19.32.197` and expose port `8111` to enable visual configuration
on local browser.

Use the following command to start a container with TeamCity Server:

```bash
docker run -d --name teamcity-server-instance -v /home/teamcity_server/_data/:/data/teamcity_server/datadir -v /home/teamcity_server/logs/:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server
```

Where `/home/teamcity_server/` is the host machine directory to serve as TeamCity Data Directory where TeamCity stores project settings and build results. Pass empty directory for the brand new start. When the mapping is not set, you will lose all the TeamCity settings on container shutdown.

Note: if the teamcity web server does not start with after running the above command, try create a new log folder:
```bash
cd /home/teamcity_server/
mv logs logs_backup
mkdir logs
# run the above command again
```

#### Launch ngrok

The TeamCity server is behind a firewall, we are using ngrok as a tunnel for external access.

Run command: `~/ngrok http -subdomain paddleci 8111` to start ngrok.

### Launch TeamCity Agent Instance

We will need at least one TeamCity agent to run builds. TeamCity build agent connects to the TeamCity server and spawns the actual build processes.

1. Make sure `nvidia-docker` is working correctly:

	Run the following command:
	```bash
	$ nvidia-docker run --rm nvidia/cuda:8.0-cudnn5-runtime-ubuntu16.04 nvidia-smi
	```

	If you see output similar to:
	```text
	+-----------------------------------------------------------------------------+
	| NVIDIA-SMI 375.51                 Driver Version: 375.51                    |
	|-------------------------------+----------------------+----------------------+
	| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
	| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
	|===============================+======================+======================|
	|   0  GeForce GTX TIT...  Off  | 0000:08:00.0     Off |                  N/A |
	| 22%   41C    P8    27W / 250W |      0MiB / 12204MiB |      0%      Default |
	+-------------------------------+----------------------+----------------------+

	+-----------------------------------------------------------------------------+
	| Processes:                                                       GPU Memory |
	|  GPU       PID  Type  Process name                               Usage      |
	|=============================================================================|
	|  No running processes found                                                 |
	+-----------------------------------------------------------------------------+
	```
	then nvidia-docker is working correctly, we can proceed to the next step.

	If the command prints error message or got stuck, use `systemctl` to start `docker` and `nvidia-docker` services:
	```bash
	$ systemctl start docker
	$ systemctl start nvidia-docker
	```

	If anything goes wrong starting the services, `systemctl status docker`, `systemctl status nvidia-docker`, `journalctl -xe` is your debugging friend.

	There are many things that could go wrong. Here are few things we encountered before:
	1. Disk out of space: run `docker rmi -f $(docker images -q -f dangling=true)` to clean dangling docker images. (we run this command every day using `crontab`)
	1. Firewall is on: run `systemctl disable firewalld` to disable firewall.

1. Launch agent

   Our Agents that need to use GPU through `nvidia-docker`, and it's hard to run `nvidia-docker` inside a docker container. So the easiest way is to run the agent natively (without using docker). Run ([reference](https://confluence.jetbrains.com/display/TCD10/Setting+up+and+Running+Additional+Build+Agents#SettingupandRunningAdditionalBuildAgents-StartingtheBuildAgent)):
   ```bash
   $ sudo /home/teamcity/bin/agent.sh start
   ```
  2 reasons to add sudo here: 1. docker need to run as root; 2. if you are not logged in as root, teamcity will have access issue when trying to update/delete docker created directories.

### Projects in CI

Currently, we have three projects on TeamCity CI system.

1. PaddlePaddle CPU and GPU Docker Images

    If new pull requests are merged into develop branch of PaddlePaddle, TeamCity will detect and build new PaddlePaddle images for both CPU and GPU. Then, they will be pushed into Docker Hub automatically.

2. PaddlePaddle GPU Unit Test

    If new pull requests are merged into develop branch of PaddlePaddle, TeamCity will pull the latest PaddlePaddle GPU image and run unit test to validate the modification. Most of pull requests are
    irrelevant to GPU, thus GPU Unit Test is triggered per hour by TeamCity.

3. PaddlePaddle Book CPU and GPU Docker Images

    If new pull requests are merged into develop branch of PaddlePaddle Book, TeamCity will detect and build new PaddlePaddle Book images for both CPU and GPU. Then, they will be pushed into Docker Hub automatically.

### How to Add New Projects in CI system

Please check out [TeamCity Documentation](https://confluence.jetbrains.com/display/TCD10/Creating+and+Editing+Projects) to find more details.

### Error Shooting

`docker logs teamcity_server_container_id` give the TeamCity server log.

If you see the following logs:
```
Database connections pool exhausted: all 50 connections are busy for 60 seconds. If this causes server slowdown or hanging, report this to TeamCity support including this log file and a set of the server thread dumps. In order to include connection taking stack traces, set internal property teamcity.db.pool.rememberBorrowerStackTrace = true
```

We need to restart the TeamCity server:

#### Restart TeamCity Server

```bash
docker stop teamcity_server_container_id
docker start teamcity_server_container_id
docker exec -it teamcity_server_container_id bash
./run_server.sh
# press: Control-P + Control-Q (detach the docker container session)
# reference: https://stackoverflow.com/a/25354585
```

#### Run out of space in /data/teamcity_server/datadir

Go to http://172.19.32.197:8111/admin/admin.html?item=cleanup , click the button "Start clean-up now"

## Reference

1. TeamCity vs Jenkins for Continuous Integration, https://www.upguard.com/articles/teamcity-vs.-jenkins-for-continuous-integration

