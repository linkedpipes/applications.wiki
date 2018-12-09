The CD is done by using a Git WebHook that notifies an process running in the LPA server to pull the latest code in master and create the required containers.

With this current approach there is a downtime. To get rid of this, we would need to add a Kubernetes cluster.