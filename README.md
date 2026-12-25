# Service Mesh & Progressive Delivery (Istio + Argo CD + Argo Rollouts)

Учебный проект, реализующий управление внутренним трафиком в Kubernetes с помощью Service Mesh: STRICT mTLS, canary-деплой (traffic splitting), автоматический анализ метрик в Prometheus, автооткат и GitOps-синхронизацию через Argo CD.

Стек: kind, Istio, Argo CD, Argo Rollouts, Prometheus, Grafana, Kiali, Git, GitHub (SSH).

---

## Архитектура

```text
Developer
   |
   v (git commit / push)
GitHub Repository (istio-gitops: capstone/)
   |
   v (sync + selfHeal)
Argo CD (namespace: argocd)
   |
   v
Namespace: capstone (istio-injection=enabled, PeerAuthentication: STRICT mTLS)
   |
   +--> Deployment: frontend (curlimages/curl)
   |       | (HTTP loop, 1 req/sec)
   |       v
   +--> Service: backend (root DNS entry)
          |
          v
     Istio VirtualService (route: primary)
          |
          +--> Service: backend-stable  --> Pods v1 / v2 (Argo Rollout)
          +--> Service: backend-canary  --> Pods v2 (canary)
                 |
                 v (metrics)
          Prometheus <--- Telemetry CR (istio_requests_total)
                 ^
                 | (PromQL check: success-rate >= 0.95)
          Argo Rollouts (AnalysisTemplate / Rollout)
                 |
                 v
          Grafana & Kiali (Observability)
```

---

## Стек и инструменты

- Кластер: kind (`sre-lab`), Kubernetes `v1.32.0`
- Service Mesh: Istio `1.29.0` (профиль `minimal`, каталог `~/istio-1.29.0`)
- GitOps: Argo CD, GitHub (SSH)
- Progressive Delivery: Argo Rollouts
- Наблюдаемость: Prometheus `v3.8.1`, Grafana `12.0.1`, Kiali `v2.21`
- Приложения: `nginx:latest` (backend), `curlimages/curl:latest` (frontend / генератор трафика)

---

## Структура репозитория

```text
~/istio-gitops/
├── nginx-mesh/                      # Базовый canary на VirtualService/DestinationRule (namespace default)
│   ├── destination-rule.yaml
│   ├── virtual-service.yaml
│   └── peer-authentication.yaml
├── rollout-demo/                    # Демо Argo Rollouts (namespace rollout-demo)
│   ├── services.yaml
│   ├── virtualservice.yaml
│   ├── analysis-template.yaml
│   ├── rollout.yaml
│   └── traffic-generator.yaml
├── capstone/                        # Итоговый сценарий (namespace capstone)
│   ├── peer-authentication.yaml     # STRICT mTLS
│   ├── backend-services.yaml        # root + stable + canary
│   ├── backend-virtualservice.yaml
│   ├── analysis-template.yaml
│   ├── backend-rollout.yaml
│   └── frontend.yaml
├── argocd-app.yaml                  # Application для nginx-mesh
├── argocd-capstone-app.yaml         # Application для capstone
└── README.md
```

---

## Ключевые манифесты

### 1. STRICT mTLS

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: capstone
spec:
  mtls:
    mode: STRICT
```

### 2. Три Service для backend

Для работы Argo Rollouts с Istio обязательны три Service с одинаковым селектором (`app: backend`):

- `backend` — корневой (DNS-имя для `VirtualService` и клиентов; без него трафик и метрики отсутствуют).
- `backend-stable` — стабильная версия.
- `backend-canary` — новая версия.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: capstone
spec:
  ports:
  - port: 80
    targetPort: 80
    name: http
  selector:
    app: backend
---
apiVersion: v1
kind: Service
metadata:
  name: backend-stable
  namespace: capstone
spec:
  ports:
  - port: 80
    targetPort: 80
    name: http
  selector:
    app: backend
---
apiVersion: v1
kind: Service
metadata:
  name: backend-canary
  namespace: capstone
spec:
  ports:
  - port: 80
    targetPort: 80
    name: http
  selector:
    app: backend
```

### 3. VirtualService

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: backend
  namespace: capstone
spec:
  hosts:
  - backend
  http:
  - name: primary
    route:
    - destination:
        host: backend-stable
      weight: 100
    - destination:
        host: backend-canary
      weight: 0
```

### 4. Telemetry (генерация метрик Istio)

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  metrics:
  - providers:
    - name: prometheus
```

### 5. AnalysisTemplate

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: capstone
spec:
  args:
  - name: service-name
  metrics:
  - name: success-rate
    interval: 10s
    successCondition: result[0] >= 0.95
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus.istio-system:9090
        query: |
          sum(irate(
            istio_requests_total{reporter="destination",destination_service=~"{{args.service-name}}.*",response_code!~"5.*"}[1m]
          )) / sum(irate(
            istio_requests_total{reporter="destination",destination_service=~"{{args.service-name}}.*"}[1m]
          ))
```

### 6. Rollout

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: backend
  namespace: capstone
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 80
        env:
        - name: VERSION
          value: "v1"
  strategy:
    canary:
      canaryService: backend-canary
      stableService: backend-stable
      trafficRouting:
        istio:
          virtualService:
            name: backend
            routes:
            - primary
      steps:
      - setWeight: 20
      - pause:
          duration: 30s
      - setWeight: 50
      - pause:
          duration: 30s
      - setWeight: 100
      analysis:
        templates:
        - templateName: success-rate
        args:
        - name: service-name
          value: backend
```

### 7. Frontend (генератор трафика)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: capstone
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: curlimages/curl:latest
        imagePullPolicy: IfNotPresent
        command: ["/bin/sh", "-c"]
        args:
        - |
          while true; do
            curl -s -o /dev/null http://backend.capstone.svc.cluster.local
            sleep 1
          done
```

### 8. Application (Argo CD)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: capstone
  namespace: argocd
spec:
  project: default
  source:
    repoURL: git@github.com:denbotanin-source/istio-gitops.git
    targetRevision: main
    path: capstone
  destination:
    server: https://kubernetes.default.svc
    namespace: capstone
  syncPolicy:
    automated:
      selfHeal: true
      prune: true
  ignoreDifferences:
  - group: argoproj.io
    kind: Rollout
    jsonPointers:
    - /status
```

---

## Как работает пайплайн и сценарии

### 1. Генерация трафика

`frontend` (`curlimages/curl:latest`) в бесконечном цикле выполняет `curl http://backend.capstone.svc.cluster.local`. Запрос перехватывается outbound Envoy (`15001`), идёт по mTLS и попадает в inbound Envoy (`15006`) пода `backend`. Sidecar пишет метрики `istio_requests_total`.

### 2. Успешный canary (v1 -> v2)

1. В Git меняется `VERSION: "v1"` -> `"v2"` в `backend-rollout.yaml`.
2. `git commit && git push`.
3. Argo CD синхронизирует `Rollout` в кластере.
4. Argo Rollouts создаёт новую ревизию, меняет веса в `VirtualService` (`20% -> 50% -> 100%`).
5. На каждом шаге `AnalysisTemplate` запрашивает Prometheus (`success-rate >= 0.95`).
6. При успехе ревизия v2 становится `stable` (селекторы `backend-stable` и `backend-canary` переключаются; `VirtualService` возвращается к `100/0`, но 100% трафика идёт на новые поды v2).

### 3. Автоматический откат (abort) при сбое

1. В `Rollout` добавляется конфиг nginx с ответом `500` и `VERSION: "v3"`.
2. После `git push` и синхронизации Rollout запускает canary `v3`.
3. `AnalysisRun` фиксирует падение success-rate ниже `0.95`. После `failureLimit: 3` анализ признаётся `Failed`.
4. Argo Rollouts автоматически делает `RolloutAborted`: `ActualWeight: 0`, ревизия v3 масштабируется в 0 (`ScaledDown`), трафик возвращается на `v2` (`# revision:2 stable`).

### 4. Откат через Git (git revert)

После `abort` кластер работает на `v2`, но в Git остаётся плохой манифест `v3`. Для синхронизации состояния:

```bash
git log --oneline
git revert <SHA_КОММИТА_V3>
git push
```

Argo CD синхронизирует Git, `Application capstone` снова переходит в `Synced / Healthy`, `Rollout` остаётся `Healthy` на ревизии `v2`. Прямой `kubectl argo rollouts undo` не используется, так как `selfHeal: true` вернёт состояние из Git.

---

## Проверка и наблюдаемость

- Prometheus (`http://localhost:9090`): `istio_requests_total{namespace="capstone"}` возвращает серии с `destination_version="v1"`/`"v2"`, `response_code="200"`, `connection_security_policy="mutual_tls"`.
- Grafana (`http://localhost:3000`): `Dashboards -> Istio -> Istio Workload Dashboard` (Workload: `backend`, Reporter: `destination`).
- Kiali (`https://localhost:20001`): `Versioned App Graph`, namespace `capstone` (узлы `frontend`, `backend v1/v2`, значок замка mTLS на рёбрах).
- Argo Rollouts CLI:

```bash
kubectl argo rollouts get rollout backend -n capstone --watch
kubectl argo rollouts history rollout backend -n capstone
```

---

## Локальный запуск (порядок восстановления окружения)

### 1. Кластер и базовые компоненты

```bash
kind create cluster --name sre-lab
kubectl label namespace default istio-injection=enabled

cd ~/istio-1.29.0
export PATH=$PWD/bin:$PATH
istioctl install --set profile=minimal -y
```

### 2. Загрузка образов в kind (потоково)

```bash
docker save --platform linux/amd64 <image>:<tag> | \
  docker exec -i sre-lab-control-plane ctr --namespace=k8s.io images import -
```

### 3. Addons и Telemetry

```bash
kubectl apply -f ~/istio-1.29.0/samples/addons/prometheus.yaml
kubectl apply -f ~/istio-1.29.0/samples/addons/grafana.yaml
kubectl apply -f ~/istio-1.29.0/samples/addons/kiali.yaml
kubectl apply -f telemetry.yaml
kubectl rollout restart deployment istiod -n istio-system
```

### 4. Argo CD и Argo Rollouts

```bash
kubectl create namespace argocd
kubectl apply --server-side --force-conflicts -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl create namespace argo-rollouts
kubectl apply --server-side --force-conflicts -n argo-rollouts \
  -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

### 5. Секрет для SSH-доступа Argo CD к GitHub

```bash
kubectl create secret generic repo-istio-gitops \
  --namespace argocd \
  --from-literal=type=git \
  --from-literal=url=git@github.com:denbotanin-source/istio-gitops.git \
  --from-file=sshPrivateKey=/home/student/.ssh/id_ed25519

kubectl label secret repo-istio-gitops -n argocd argocd.argoproj.io/secret-type=repository
kubectl patch secret repo-istio-gitops -n argocd --type merge -p '{"stringData":{"insecure":"true"}}'
```

### 6. Применение capstone

```bash
kubectl create namespace capstone
kubectl label namespace capstone istio-injection=enabled --overwrite
kubectl apply -f ~/istio-gitops/capstone/
kubectl apply -f ~/istio-gitops/argocd-capstone-app.yaml
```

### Port-forward

```bash
kubectl port-forward svc/prometheus 9090:9090 -n istio-system &
kubectl port-forward svc/grafana 3000:3000 -n istio-system &
kubectl port-forward svc/kiali 20001:20001 -n istio-system &
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
```

---

## Известные особенности и решения

1. **Несовместимость версий Istio и Kubernetes**  
   Istio 1.32+ требует Kubernetes 1.33+, кластер работает на v1.32.0. Решение: использовать Istio `1.29.0`.

2. **Ошибка `kind load docker-image`: `content digest not found` / `mismatched image rootfs`**  
   Причина: Docker 29+ и multi-arch образы. Решение: сохранять только платформу `linux/amd64` и импортировать через `ctr`:

   ```bash
   docker save --platform linux/amd64 <image> | \
     docker exec -i sre-lab-control-plane ctr --namespace=k8s.io images import -
   ```

3. **Зависание подов в `ContainerCreating` / `Pulling` на теге `latest`**  
   Причина: для `latest` по умолчанию `imagePullPolicy: Always`, а внешний реестр недоступен. Решение: `imagePullPolicy: IfNotPresent` или явный тег.

4. **Ошибка `metadata.annotations: Too long` при установке CRD (Argo CD / Argo Rollouts)**  
   Решение: применять манифесты с `--server-side --force-conflicts`.

5. **`istioctl ... -l app=...` -> `unknown shorthand flag 'l'`**  
   `istioctl` не поддерживает выбор по меткам. Решение: обращаться по `deployment/<name>.<namespace>` или `<pod>.<namespace>`.

6. **Пустой Prometheus (`istio_requests_total` отсутствует)**  
   Причины и решения:
   - отсутствует CR `Telemetry` с провайдером `prometheus` в `istio-system` -> создать и перезапустить `istiod` и поды;
   - нет трафика -> запустить генератор запросов;
   - в `nginx:latest` нет `wget`/`curl` -> использовать `curlimages/curl:latest`.

7. **`Rollout` в состоянии `Degraded: AnalysisTemplate 'success-rate' not found`**  
   Причина: `AnalysisTemplate` не создан в том же namespace до создания `Rollout`. Решение: создать шаблон первым.

8. **Метрики не появляются в `capstone`**  
   Причина: отсутствует корневой Service `backend` (были только `backend-stable` и `backend-canary`). Без DNS-имени запросы не доходят до Envoy. Решение: создать три Service с общим селектором.

9. **Argo CD не клонирует репозиторий по SSH (`Permission denied (publickey)`)**  
   Причина: в Secret попал публичный ключ `.pub` вместо приватного, либо не стоит метка `argocd.argoproj.io/secret-type=repository`. Решение: использовать файл без `.pub`, проверить первую строку (`-----BEGIN OPENSSH PRIVATE KEY-----`) и метку секрета.

10. **`git push` запрашивает логин/пароль или `No configured push destination`**  
    Причина: remote указывает на HTTPS или не настроен. Решение:

    ```bash
    git remote set-url origin git@github.com:denbotanin-source/istio-gitops.git
    ```

11. **Отсутствует команда `kubectl argo rollouts`**  
    Решение: установить плагин:

    ```bash
    curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
    chmod +x kubectl-argo-rollouts-linux-amd64
    sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
    ```

12. **Зависание kind-кластера после перезапуска Docker (`etcd failed`, `EOF`, `crictl DeadlineExceeded`)**  
    Решение: пересоздать кластер (`kind delete cluster --name sre-lab && kind create cluster --name sre-lab`) и восстановить компоненты/образы по инструкции выше.

---

## Проверка готовности

- Кластер `sre-lab` работает, `istiod`, Prometheus, Grafana, Kiali и Argo CD в `Running`.
- Namespace `capstone` помечен `istio-injection=enabled`, применён `PeerAuthentication` `STRICT`.
- Поды `backend` и `frontend` запущены в `2/2 Running`.
- `curl` из `frontend` к `backend` возвращает `200 OK` (`server: envoy`).
- Prometheus отдаёт `istio_requests_total{namespace="capstone"}` с `connection_security_policy="mutual_tls"` и `response_code="200"`.
- В Kiali отображается граф `capstone` с mTLS и версиями `backend v1/v2`.
- Argo CD Application `capstone` в статусе `Synced / Healthy`, `selfHeal` и `prune` включены.
- Canary `v2` проходит шаги `20% -> 50% -> 100%` с `AnalysisRun Successful`.
- Сломанная версия `v3` (HTTP 500) приводит к `RolloutAborted`, трафик возвращается на `v2`, `# revision:2 stable`.
- Откат `git revert` + `git push` синхронизирует Git и кластер обратно к `Healthy`.
