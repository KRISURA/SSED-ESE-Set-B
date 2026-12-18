# Campus Eats | Kubernetes deployment and monitoring

AI316B · Set B · Sushant Sharma · 202401100400196 · AIML C

[Original question paper](EXAM_SET_B.md) · [Evidence](screenshots/) · [Fork](https://github.com/KRISURA/SSED-ESE-Set-B)

The Angular application serves a sample menu and accepts demo orders. Nginx forwards /api requests to the Spring Boot Service. Spring connects to MySQL through cluster DNS. The starter controller returns an in-memory menu and a demo confirmation. It does not write orders to MySQL. The MySQL volume stores the database files.

    Browser -> frontend:80 (Nginx) -> backend:8080 (Spring Boot) -> mysql:3306
    Grafana:3000 -> Prometheus:9090 -> backend:8080/actuator/prometheus

## Q1 · Reproduce the deployment

Use Windows PowerShell from the cloned repository root. Install Git, Docker Desktop with Linux containers, and kubectl. Use a running Kubernetes cluster with a default StorageClass. The tested context was docker-desktop (Kind, Kubernetes 1.36.1). Node and Java build inside Docker. Check the context before applying anything.

~~~powershell
git remote -v
kubectl config current-context
kubectl get nodes
kubectl get storageclass
~~~

### Images

[Frontend v1](https://hub.docker.com/r/sushant2901/food-frontend/tags) · [Backend v1](https://hub.docker.com/r/sushant2901/food-backend/tags)

The manifests use the published images. To rebuild, use the commands below. Only push to a registry you control. For another account, change the image names in both Deployments as well.

~~~powershell
docker build -t sushant2901/food-frontend:v1 frontend
docker build -t sushant2901/food-backend:v1 backend
docker login
docker push sushant2901/food-frontend:v1
docker push sushant2901/food-backend:v1
docker buildx imagetools inspect sushant2901/food-frontend:v1
docker buildx imagetools inspect sushant2901/food-backend:v1
~~~

### Database and application

The ConfigMap supplies the MySQL host, database and Spring port. Spring receives SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD. Only MySQL receives the root password. Generate both passwords once in memory. Do not apply the Secret template directly or replace credentials for an existing database volume.

~~~powershell
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
$existing = kubectl -n food-ordering get secret mysql-secret --ignore-not-found -o name
if ($LASTEXITCODE) { throw "Secret lookup failed" }
if (!$existing) {
  $text = Get-Content k8s/02-secret.yaml -Raw
  foreach ($key in 'MYSQL_PASSWORD','MYSQL_ROOT_PASSWORD') {
    $text = $text.Replace(('${'+$key+'}'), [guid]::NewGuid().ToString('N'))
  }
  $text | kubectl create -f -
  $text = $null
  if ($LASTEXITCODE) { throw "Secret creation failed" }
}
kubectl apply -f k8s/03-database-pvc.yaml -f k8s/04-database.yaml
kubectl -n food-ordering rollout status deployment/mysql
kubectl apply -f k8s/05-backend.yaml -f k8s/06-frontend.yaml
kubectl -n food-ordering rollout status deployment/backend
kubectl -n food-ordering rollout status deployment/frontend
kubectl -n food-ordering get pods,svc,pvc
kubectl get --raw /api/v1/namespaces/food-ordering/services/backend:8080/proxy/health
kubectl get --raw /api/v1/namespaces/food-ordering/services/backend:8080/proxy/actuator/health
~~~

MySQL mounts mysql-data (1 GiB) at /var/lib/mysql. The backend uses /health for both probes. CPU and memory requests / limits are 250m and 256Mi / 1000m and 768Mi for Spring, 50m and 32Mi / 250m and 128Mi for Nginx.

### Access and test

Try [NodePort 30080](http://localhost:30080). On the test laptop it refused connections. Docker Desktop also reported an unhealthy Kind registry mirror, while kubectl showed a Ready node and successful pulls. The verified browser route uses the permitted fallback. Keep this command running in a separate PowerShell window.

~~~powershell
kubectl -n food-ordering port-forward svc/frontend 18080:80 --address 127.0.0.1
~~~

Open [Campus Eats](http://127.0.0.1:18080). Confirm three menu items and click **Place demo order**. The browser received HTTP 200 for GET /api/menu and POST /api/orders, with confirmation FOOD-1797585734891. All localhost links require the cluster and corresponding port-forward on the viewing machine.

## Q2 · Monitor the same deployment

Spring Boot Actuator and Micrometer expose HTTP counters and histograms. Prometheus scrapes [the configured target](prometheus/prometheus.yml) every 15 seconds via the backend ClusterIP. Grafana uses a separate persistent volume.

~~~powershell
kubectl -n food-ordering create configmap prometheus-config --from-file=prometheus/prometheus.yml --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f prometheus/deployment.yaml
kubectl -n food-ordering rollout status deployment/prometheus
$existing = kubectl -n food-ordering get secret grafana-admin --ignore-not-found -o name
if ($LASTEXITCODE) { throw "Secret lookup failed" }
if (!$existing) {
  @{apiVersion='v1';kind='Secret';metadata=@{name='grafana-admin';namespace='food-ordering'};stringData=@{password=[guid]::NewGuid().ToString('N')}} | ConvertTo-Json | kubectl create -f -
  if ($LASTEXITCODE) { throw "Secret creation failed" }
}
kubectl apply -f grafana/deployment.yaml
kubectl -n food-ordering rollout status deployment/grafana
kubectl get --raw /api/v1/namespaces/food-ordering/services/backend:8080/proxy/actuator/prometheus
~~~

Run each port-forward in its own PowerShell window.

~~~powershell
kubectl -n food-ordering port-forward svc/prometheus 9090:9090 --address 127.0.0.1
kubectl -n food-ordering port-forward svc/grafana 3000:3000 --address 127.0.0.1
~~~

Check [Targets](http://127.0.0.1:9090/targets) for food-ordering-spring **UP**. Generate demo traffic from a separate terminal and allow at least two scrapes before inspecting [Prometheus](http://127.0.0.1:9090/query).

~~~powershell
$base = 'http://127.0.0.1:18080/api'
1..36 | ForEach-Object {
  $menu = Invoke-RestMethod "$base/menu"
  if ($_ % 6 -eq 0) {
    $body = @{items=@($menu[0])} | ConvertTo-Json -Depth 4
    Invoke-RestMethod "$base/orders" -Method Post -ContentType 'application/json' -Body $body
  }
  Start-Sleep -Milliseconds 1500
}
~~~

### PromQL and observed results

The five-minute windows include all instrumented HTTP routes, including probes. Values change with traffic and scrape time.

1. Mean requests per second across all routes. Observed 0.439 req/s.

~~~promql
sum(rate(http_server_requests_seconds_count[5m]))
~~~

2. Estimated 95th percentile latency in seconds from cumulative histogram buckets. Observed 0.03219 s (32.19 ms).

~~~promql
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
~~~

3. Server errors per second. The query returned an empty vector. Only status 200 was present at verification. This is not a measured zero.

~~~promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
~~~

### Restore Grafana on a fresh installation

The following PowerShell block authenticates locally without printing the password. Run once on an empty Grafana instance. It creates the same data source UID, imports the [dashboard](grafana/dashboard.json) and restores the live [alert](grafana/alert-rule.json). The alert export has an empty folder name, so the API request explicitly assigns the Food Ordering folder.

~~~powershell
$g = 'http://127.0.0.1:3000'
$encoded = kubectl -n food-ordering get secret grafana-admin -o jsonpath='{.data.password}'
$password = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
$login = @{user='admin';password=$password} | ConvertTo-Json
Invoke-RestMethod "$g/login" -Method Post -ContentType application/json -Body $login -SessionVariable gs | Out-Null
$login = $encoded = $password = $null
function Send-FoodGrafanaConfig($path,$data,$method='Post') {
  Invoke-RestMethod "$g/api/$path" -WebSession $gs -Method $method -ContentType application/json -Body ($data | ConvertTo-Json -Depth 50)
}
Send-FoodGrafanaConfig 'datasources' @{name='Prometheus';uid='food-prometheus';type='prometheus';access='proxy';url='http://prometheus:9090';isDefault=$true;jsonData=@{timeInterval='15s';httpMethod='POST'}}
Invoke-RestMethod "$g/api/datasources/uid/food-prometheus/health" -WebSession $gs
$d = Get-Content grafana/dashboard.json -Raw -Encoding UTF8 | ConvertFrom-Json
Send-FoodGrafanaConfig 'dashboards/db' @{dashboard=$d;overwrite=$false}
Send-FoodGrafanaConfig 'folders' @{uid='food-alerts';title='Food Ordering'}
$group = (Get-Content grafana/alert-rule.json -Raw | ConvertFrom-Json).groups[0]
$rule = $group.rules[0]
$rule | Add-Member folderUID 'food-alerts'
$rule | Add-Member ruleGroup $group.name
Send-FoodGrafanaConfig 'v1/provisioning/folder/food-alerts/rule-groups/Backend%20latency' @{name=$group.name;folderUid='food-alerts';interval=30;rules=@($rule)} 'Put'
~~~

For browser access, sign in as admin with the local grafana-admin Secret using a trusted Kubernetes secret viewer. Keep it out of screenshots and Git. Open [Food Ordering Application Performance](http://127.0.0.1:3000/d/food-performance/food-ordering-application-performance). The dashboard shows request rate, p95 latency and 5xx rate. The third panel falls back to zero for a missing rate only when the scrape target is UP. No kube-state-metrics exporter or kube_pod_status_ready series was available, so the conditional readiness panel is omitted.

### Alert evaluation

[High Backend Response Latency](http://127.0.0.1:3000/alerting/grafana/food-live-p95/view) evaluates every 30 seconds. Query A gates the p95 result on at least five estimated API requests in five minutes. B checks A > 1 second continuously for two minutes. No data maps to OK and evaluation errors to Error. The live rule was Normal.

For a controlled demonstration, use a separate rule with a unique UID and simulation label, the same threshold and timing, and query A set to **vector(1.5) and on() (vector(10) >= 5)**. This synthetic test entered Pending and then Firing after two minutes. It was paused after capture. Only the live rule is exported.

## Evidence index

[Open all numbered PNGs](screenshots/). Files 02–07 and 10–11 are browser-rendered command reports using actual outputs. Other images show the relevant interfaces.

| Files | Verification |
|---|---|
| 01–04 | Fork, clone, multi-stage builds and Docker Hub digests |
| 05–07 | Running application Pods, Services and Bound MySQL claim |
| 08–10 | Menu, demo confirmation and backend health |
| 11–12 | HTTP histogram and UP target |
| 13–15 | Three PromQL results, including the empty 5xx vector |
| 16–17 | Successful data source test and populated dashboard |
| 18–19 | Live alert configuration and separate simulated firing |
