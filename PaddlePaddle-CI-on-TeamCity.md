# PaddlePaddle CI on TeamCity

## Continuous Integration

Continuous Integration (CI) is one of the formative concepts, driven by a need to regularly integrate new and changed code back into the master repository. Teams compile software, and run it through a series of tests in a production-identical development environment to ensure the success of the build.

[TeamCity](https://www.jetbrains.com/teamcity/?fromMenu) is a proprietary offering by [JetBrains](https://www.jetbrains.com/), which serve as CI tools that allow developers to integrate code branches during the development process and run a series of automated tests against them.

To reduce the burden of deploying and maintaining PaddlePaddle, we adopted a novel approach whereby we specifically built the latest PaddlePaddle image within TeamCity Agent Docker Container, then run unit test on the new generated container.

## Reference

1. TeamCity vs Jenkins for Continuous Integration, https://www.upguard.com/articles/teamcity-vs.-jenkins-for-continuous-integration

