Welcome to the `metricwise_odoo` wiki!

MetricWise is using Odoo 15 Community edition. Their repository is based on direct changes to Odoo's core code using a patching system, which can be treated as a black box for Blue Stingray's purposes. For updates, we can branch off of `15.0`, make the required changes, then submit a PR upstream to MetricWise/odoo and its `15.0` branch.

## Project Setup

### Clone the project

For simplicity, you may want to clone just the `15.0` branch to start

```
git clone --depth=1 --branch=15.0 git@github.com:gobluestingray/metricwise_odoo.git metricwise
```

### First-time setup

* Create or edit the `.git/info/exclude` file so that it contains the following:
    * _This ensures that the Docker-related files are not added to the repo. MetricWise has their own process for this, so we want to keep ours out of things._

```
docker
docker-compose.yml
```

* Patch the repo to add the Blue Stingray Docker-related setup

### Run the project

Currently, there is minimal configuration available. Check out the `feature/15.0/dockerize` branch, then you can `docker-compose up -d` and access the site at http://localhost:8069