# Using the Jenkins Shared Library in This Project

This repo demonstrates how to use the custom Jenkins Shared Library for CI/CD automation.

**How to use:**
1. Jenkins is configured with the shared library (name: `jenkins-shared-library`).
2. The Jenkinsfile in this repo shows how to call shared steps like `buildJar()`, `dockerLogin()`, `buildImage()`, and `dockerPush()`.

The shared library lives in its own repo and is referenced at the top of the Jenkinsfile with:
```groovy
@Library('jenkins-shared-library') _
```
This keeps pipeline logic clean and reusable across all projects.
