# Minimum Viable Product (MVP): GitOps-розгортання «AsciiArtify» через ArgoCD

## 1. Мета етапу MVP

Перевести локальну інфраструктуру (`k3d` + `ArgoCD`) із режиму Proof of Concept у повноцінний автоматизований GitOps-цикл доставки застосунку:
* створити власний fork репозиторію продукту (`go-demo-app`) для контролю конфігурації та маніфестів;
* налаштувати `Application` в ArgoCD із політикою автоматичної синхронізації (**Auto-Sync**, **Prune**, **Self-Heal**);
* підтвердити автоматичне відстеження змін у Git та їхнє розгортання в кластері Kubernetes без ручного втручання.

---

## 2. Налаштування GitOps-пайплайна

### 2.1. Репозиторій продукту (Fork)
* **Оригінальний репозиторій:** `https://github.com/den-vasyliev/go-demo-app`
* **Робочий fork для MVP:** `https://github.com/VadymChutur/go-demo-app`

### 2.2. Конфігурація ArgoCD Application
* **Project:** `default`
* **Source Repository:** `https://github.com/<username>/go-demo-app`
* **Target Revision:** `HEAD`
* **Destination Cluster:** `https://kubernetes.default.svc`
* **Sync Policy:** `Automatic` (`Prune Resources: enabled`, `Self Heal: enabled`)

### 2.3. Оптимізація інтервалу опитування для локального середовища
За замовчуванням ArgoCD перевіряє зміни в Git кожні 3 хвилини (`180s`). Оскільки локальний кластер `k3d` не має публічного IP для прийому GitHub Webhooks, для швидкого зворотного зв'язку під час розробки та демонстрації інтервал опитування зменшено до `15s`:

```bash
# Reduce ArgoCD Git polling interval from 3m to 15s for local MVP workflow
kubectl patch configmap argocd-cm -n argocd --type merge -p '{"data":{"timeout.reconciliation":"15s"}}'

# Restart application controller to apply the updated reconciliation timeout
kubectl rollout restart statefulset argocd-application-controller -n argocd
kubectl rollout status statefulset argocd-application-controller -n argocd
```

---

## 3. Демонстрація

### 3.1. Розгортання застосунку на інфраструктурі `k3d` + `ArgoCD`

![MVP Application Deployment Demo](./mvp-deploy-demo.gif)

### 3.2. Автоматична синхронізація змін із Git (Auto-Sync)

Після внесення змін у маніфести в репозиторії-форку та виконання `git push`, ArgoCD автоматично виявив розбіжність (`OutOfSync`), запустив синхронізацію без ручного підтвердження та привів стан ресурсів у кластері до цільового стану в Git (`Synced` / `Healthy`).

![ArgoCD Auto-Sync Demo](./mvp-autosync-demo.gif)

---

## 4. Результати та подальші кроки

Побудована інфраструктура забезпечує повний цикл безперервної доставки (CD) для MVP команди **AsciiArtify**:
* єдиним джерелом правди (Single Source of Truth) є Git-репозиторій;
* будь-які коміти в цільову гілку автоматично застосовуються в кластері, а ручні відхилення (configuration drift) усуваються механізмом **Self-Heal**;
* для переходу в staging/production достатньо перенести ті самі маніфести ArgoCD у керований хмарний кластер (EKS/GKE) і замінити polling на **GitHub Webhooks** для миттєвої реакції на коміти.
