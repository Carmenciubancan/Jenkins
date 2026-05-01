# GitLab Webhook Trigger for Jenkins

This project shows how to trigger a Jenkins pipeline on every GitLab push.

## 1) Jenkins: Install GitLab Plugin
- Manage Jenkins > Manage Plugins
- Install: GitLab Plugin

## 2) Jenkins: Add GitLab Credentials
- Manage Jenkins > Credentials
- Add a Personal Access Token (PAT) from GitLab
- Save the credential ID (example: `gitlab-token`)

## 3) Jenkins: Configure GitLab Connection
- Manage Jenkins > Configure System
- GitLab section:
  - Connection name: `gitlab`
  - GitLab host URL: `https://gitlab.com`
  - Credentials: select the PAT credential ID
  - Test connection

## 4) Jenkins Job: Enable GitLab Trigger
- In your job configuration:
  - Source Code Management: point to your GitLab repo
  - Build Triggers: enable **Build when a change is pushed to GitLab**
  - Note the webhook URL Jenkins shows in the job configuration page

## 5) GitLab: Add Webhook
- Project Settings > Webhooks
- URL: paste the Jenkins webhook URL
- Trigger: Push events
- Add webhook and test it

## 6) Verify
- Push a commit to the repo
- Jenkins should automatically start a build

## Example Pipeline
See [Jenkinsfile.webhook](Jenkinsfile.webhook) for a minimal pipeline that builds a Maven project.
