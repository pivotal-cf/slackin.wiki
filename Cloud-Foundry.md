###Deploying slackin to Cloud Foundry

#### Pre-requisites

* Have a CF installation ready, or sign up for a trial account if you do not already have one: https://www.cloudfoundry.org/learn/certified-providers/

* Install the CF CLI: https://github.com/cloudfoundry/cli#downloads

#### Create an application manifest

Create the application manifest as `manifest.yml`

Sample manifest:

```
---
applications:
- name: slack
  command: slackin <your-slack-team-domain> <your-slack-api-key>
  memory: 256M
  disk_quota: 128M
  instances: 2   # 2 allows for high-availability and zero-downtime deploys
  buildpack: https://github.com/cloudfoundry/nodejs-buildpack
  host: slack
  domain: <your-domain>
  path: .
```

#### Deploy your slackin application

* Place the `manifest.yml` in the root of the slackin repository
* `cf push`



