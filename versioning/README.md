# Dynamic Versioning Pipeline (Jenkins)

This project demonstrates a Jenkins pipeline that:
- bumps the patch version,
- builds a Java app and cleans old artifacts,
- builds a Docker image with a dynamic tag,
- pushes the image to Docker Hub,
- commits the version update back to GitLab,
- avoids trigger loops by skipping CI on the version-bump commit.

## Requirements
- Jenkins credentials:
  - `docker-hub-repo` (Docker Hub username/password)
  - `gitlab-push-token` (GitLab PAT with repo write access)
- Docker installed on the Jenkins agent
- A GitLab repository with Maven project

## How It Works
- The pipeline reads the Maven version, increments the patch number, and updates `pom.xml`.
- It builds the JAR, builds and pushes a Docker image tagged with the new version.
- It commits the version change with `[ci skip]` in the message to avoid triggering the webhook again.

## Notes
- Replace the Docker image name and Git repository URL in the Jenkinsfile.
- The `gitlab-push-token` must map to a real Jenkins credential ID.
