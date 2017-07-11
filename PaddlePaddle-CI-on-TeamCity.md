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

Here, we launch a TeamCity server on `172.19.32.20` and expose port `8111` to enable visual configuration
on local browser.

Use the following command to start a container with TeamCity Server:

```bash
docker run -d --name teamcity-server-instance -p 8111:8111 -v ~/data/teamcity:/data/teamcity jetbrains/teamcity-server
```

Where `~/data/teamcity` is the host machine directory to serve as TeamCity Data Directory where TeamCity stores project settings and build results. Pass empty directory for the brand new start. When the mapping is not set, you will lose all the TeamCity settings on container shutdown.

### Launch TeamCity Agent Instance

Official TeamCity Agent [Docker Image](https://hub.docker.com/r/jetbrains/teamcity-agent/)

You will need at least one TeamCity agent to run builds. TeamCity build agent connects to the TeamCity server and spawns the actual build processes.

Use the following command to start a container with TeamCity agent running inside:

```bash
docker run -d --name teamcity-agent-instance -e SERVER_URL="http://172.19.32.20:8111" --privileged  -v /data/teamcity_agent/conf:/data/teamcity_agent/conf -v /var/run/docker.sock:/var/run/docker.sock -v /opt/buildagent/work:/opt/buildagent/work jetbrains/teamcity-agent
```

where `SERVER_URL="http://172.19.32.20:8111"` is full URL for TeamCity server, accessible by the agent.

**NOTE:** Because we need to build the latest PaddlePaddle image within TeamCity agent container, then run unit test based upon generated image. The container should be run with `—privileged` flag to enable new Docker daemon running within your container.

For Agents that need to use GPU through `nvidia-docker`, this method does not work, since `nvidia-docker` is not visible inside the container. We need to launch the build agent without docker through `./bin/agent.sh start`: See [here](https://confluence.jetbrains.com/display/TCD10/Setting+up+and+Running+Additional+Build+Agents#SettingupandRunningAdditionalBuildAgents-StartingtheBuildAgent).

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

## Reference

1. TeamCity vs Jenkins for Continuous Integration, https://www.upguard.com/articles/teamcity-vs.-jenkins-for-continuous-integration

