## Continuous Integration

Continuous Integration (CI) is one of the formative concepts, driven by a need to regularly integrate new and changed code back into the master repository. Teams compile software, and run it through a series of tests in a production-identical development environment to ensure the success of the build.

[TeamCity](https://www.jetbrains.com/teamcity/?fromMenu) is a proprietary offering by [JetBrains](https://www.jetbrains.com/), which serve as CI tools that allow developers to integrate code branches during the development process and run a series of automated tests against them.

To reduce the burden of deploying and maintaining PaddlePaddle, we adopted a novel approach whereby we specifically built the latest PaddlePaddle image within TeamCity agent container, then run unit test based upon generated image.

## Build Docker-based CI System

### Launch TeamCity Server Instance

Here, we launch a TeamCity server on `172.19.32.20` and expose port `8111` to enable visual configuration
on local browser.

```bash
docker run -d --name teamcity-server-instance -p 8111:8111 -v ~/data/teamcity:/data/teamcity jetbrains/teamcity-server
```

To login and monitor the status of tasks, simply click the following dashboard.

Current [CI DashBoard](http://172.19.32.20:8111/)

```bash
# login Account: admin
# login Password: dev-paddle
```

### Launch TeamCity Agent Instance

```
docker run -d --name teamcity-agent-instance -e SERVER_URL="http://172.19.32.20:8111" --privileged  -v /data/teamcity_agent/conf:/data/teamcity_agent/conf -v /var/run/docker.sock:/var/run/docker.sock -v /opt/buildagent/work:/opt/buildagent/work jetbrains/teamcity-agent
```


## Reference

1. TeamCity vs Jenkins for Continuous Integration, https://www.upguard.com/articles/teamcity-vs.-jenkins-for-continuous-integration

