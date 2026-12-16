# Proof of Concept (PoC): Розгортання GitOps-системи ArgoCD на k3d для «AsciiArtify»

## 1. Мета PoC

Підтвердити технічну можливість побудови локального GitOps-процесу на базі затвердженого на етапі Concept інструменту **k3d** та системи безперервної доставки **ArgoCD**. У межах PoC реалізовано:
* розгортання локального багатовузлового Kubernetes-кластера (`k3d`);
* встановлення **ArgoCD** у виділений namespace;
* налаштування безпечного доступу команди до веб-інтерфейсу (GUI) ArgoCD;
* перевірку повного циклу синхронізації тестового застосунку з Git-репозиторію.

---

## 2. Передумови (Prerequisites)

На робочій машині розробника (або в GitHub Codespaces) мають бути встановлені:
* **Docker Engine** (або альтернативний сумісний runtime);
* **kubectl**;
* **k3d**.

---

## 3. Інструкція розгортання та отримання доступу до ArgoCD UI

### Крок 1. Створення локального кластера Kubernetes (`k3d`)

```bash
# Create a k3d cluster with 1 control-plane and 1 worker node
k3d cluster create asciiartify-poc --agents 1

# Verify all nodes are Ready
kubectl get nodes
```

### Крок 2. Встановлення ArgoCD

```bash
# Create dedicated namespace and apply official stable manifests
kubectl create namespace argocd
kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)

# Wait until the API/UI server is ready
kubectl wait --for=condition=available --timeout=300s deployment/argocd-server -n argocd

# Verify all ArgoCD pods are Running
kubectl get pods -n argocd
```

### Крок 3. Отримання початкового пароля адміністратора

Обліковий запис за замовчуванням — **`admin`**. Згенерований пароль зберігається у Kubernetes Secret `argocd-initial-admin-secret`:

```bash
# Decode the initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### Крок 4. Відкриття доступу до графічного інтерфейсу (GUI)

Для локального PoC найшвидший і найнадійніший спосіб отримати доступ до UI без налаштування зовнішніх DNS і TLS-сертифікатів — прокидання порту напряму до сервісу `argocd-server`:

```bash
# Forward local port 8080 to ArgoCD HTTPS port 443
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

* **Локально / на ВМ:** відкрити у браузері `https://localhost:8080` (при підключенні до віддаленої ВМ по SSH попередньо прокинути порт через `ssh -L 8080:localhost:8080 user@<vm-ip>`).
* **У GitHub Codespaces:** відкрити вкладку **Ports**, перемкнути протокол порту `8080` на **HTTPS** та перейти за згенерованим посиланням.
* **Вхід:** підтвердити виняток для самопідписаного сертифіката (стандартна поведінка для локального PoC), ввести логін `admin` та пароль із Кроку 3.

### Крок 5. Перевірка розгортання застосунку (Smoke Test)

У веб-інтерфейсі ArgoCD (`+ NEW APP`) розгорнуто тестовий застосунок `guestbook` із офіційного репозиторію Argo:
* **Project Name:** `default`
* **Repository URL:** `https://github.com/argoproj/argocd-example-apps.git`
* **Path:** `guestbook`
* **Cluster URL:** `https://kubernetes.default.svc`
* **Namespace:** `default`

Після синхронізації (**SYNC**) усі ресурси (`Deployment`, `Service`, `Pod`) перейшли у статус **Synced / Healthy**.

---

## 4. Демонстрація

### 4.1. Розгортання кластера `k3d` та встановлення ArgoCD (CLI)

![k3d and ArgoCD CLI Setup Demo](./poc-cli-demo.gif)

### 4.2. Доступ до веб-інтерфейсу ArgoCD та деплой застосунку (GUI)

![ArgoCD GUI and Application Deployment Demo](./poc-gui-demo.gif)

---

## 5. Рекомендації щодо безпеки та переходу до MVP

Система ArgoCD розгорнута і готова до підключення маніфестів **AsciiArtify**. Перед переходом до етапу MVP команді рекомендовано:

1. **Змінити пароль `admin` та видалити початковий секрет:** оновити пароль у розділі *User Info → Update Password* і видалити `argocd-initial-admin-secret` із кластера (`kubectl delete secret argocd-initial-admin-secret -n argocd`).
2. **Налаштувати RBAC та SSO:** замість спільного облікового запису `admin` створити окремі ролі для розробників (наприклад, через інтеграцію з GitHub OAuth/Dex).
3. **Замінити `port-forward` на Ingress із TLS:** використати вбудований у `k3d` Traefik Ingress (або хмарний Ingress Controller у staging/prod) із валідними сертифікатами (cert-manager).
4. **Структурувати GitOps-репозиторій:** винести Kubernetes-маніфести або Helm-чарти `AsciiArtify` в окрему директорію/репозиторій і налаштувати `Application` з автоматичною синхронізацією (`Auto-Sync` + `Self-Heal`).
