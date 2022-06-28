Welcome to the `metricwise_odoo` wiki!

MetricWise is using Odoo 15 Community edition. Their repository is based on direct changes to Odoo's core code using a patching system, which can be treated as a black box for Blue Stingray's purposes. For updates, we can branch off of `15.0`, make the required changes, then submit a PR upstream to MetricWise/odoo and its `15.0` branch.

## Project Setup

### Clone the project

For simplicity, you may want to specify the `15.0` branch to start

```
git clone --branch=15.0 git@github.com:gobluestingray/metricwise_odoo.git metricwise
```

### First-time setup

* Create or edit the `.git/info/exclude` file so that it contains the following:
    * _This ensures that the Docker-related files are not added to the repo. MetricWise has their own process for this, so we want to keep ours out of things._

```
docker
docker-compose.yml
```

* Patch the repo to add the Blue Stingray Docker-related setup
    1. Download [the patch file](https://gist.github.com/bluestingray/a2efa5319a816160f0e9791a53e20b52)
    2. Apply the patch

```
cd /path/to/repo_root
patch -p1 < /path/to/metricwise_docker.patch
```

## Running the project

After performing [First-Time Setup](#first-time-setup), you can use `docker-compose` commands normally. Get started with `docker-compose up -d` and access the site at http://localhost:8069

## Logging

The Odoo log can be monitored using

```
tail -f docker/log/odoo.log
```

## Debugging

This project doesn't have access to `invoke` commands, so how do we `invoke debug`? We can add `ipdb`'s `set_trace` in our code as normal. In order to monitor the breakpoints, we can run the following command:

```
docker attach --detach-keys="ctrl-c" $(docker ps -q --filter name=<directory_name>_<container_name>)
```

For example, if you cloned this repo into a default directory named `metricwise_odoo`, then that command would look like:

```
docker attach --detach-keys="ctrl-c" $(docker ps -q --filter name=metricwise_odoo_web)
```

## Branches, Commits, and PR Descriptions

For MetricWise, branch names and commit messages will be slightly different than our normal format.

* For Branches, omit the PM Task Number from the branch name.
```
 feature/15.0/example
```
* For Commits, prepend the Jira Task Number to the commit message. Additionally, exclude the Task Link in the commit messages.
```
[BLUE-1][ADD]...
```
* Since we are omitting the Task Link in the commit messages, we will instead be manually adding this to the PR description when creating the Pull Request. This should maintain the same format as our current PR descriptions. This is to keep the link to our internal task, while keeping our internal processes out of the actual commits.


## Creating Upstream PRs

* Once a PR has been approved internally, it will then be submitted to MetricWise for review. This will be done by creating a second Pull Request into the upstream repo, MetricWise/odoo. This second PR will not be merged, but instead a patch will be generated from it once approved by MetricWise.

* To open a Pull Request to the upstream repo, go to the Pull Requests Tab, and select the New Pull Request button. Set the base repository to MetricWise/odoo on the 15.0 branch.