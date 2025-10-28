## Making a copy of a helm chart into a private artifact

```sh
# Adding the chart to locals
helm repo add <chart-id> <chart-url>

# Updates the chart list
helm repo update 

# Get chart as tgz file
helm pull <chart-id> --version <chart-version>
```