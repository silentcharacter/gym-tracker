# Деплой через GitHub Actions

Workflow [deploy.yml](../.github/workflows/deploy.yml) запускается при пуше в `main` (кроме правок
только в `*.md` и `spec/`) или вручную: Actions → Deploy → Run workflow. Он прогоняет линтер и тесты,
затем выполняет тот же `firebase deploy`, что и при ручном деплое.

Доступ к Google Cloud — через Workload Identity Federation: GitHub получает короткоживущий токен,
постоянного ключа нет. Токен выдаётся только этому репозиторию и только для ветки `main`.
`BOT_TOKEN` в GitHub не нужен: функция берёт его из Secret Manager.

## Разовая настройка

### 1. Google Cloud

Открыть [Cloud Shell](https://shell.cloud.google.com/?project=gym-tracker-tg) под аккаунтом владельца
проекта и вставить целиком:

```bash
(
set -e
PROJECT_ID=gym-tracker-tg
REPO=silentcharacter/gym-tracker
SA=github-deploy@$PROJECT_ID.iam.gserviceaccount.com
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
POOL=projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github

gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com \
  cloudresourcemanager.googleapis.com cloudbilling.googleapis.com --project $PROJECT_ID

gcloud iam service-accounts create github-deploy --project $PROJECT_ID
sleep 15   # новый аккаунт виден в IAM не сразу

for ROLE in firebase.viewer firebasehosting.admin firebaserules.admin datastore.indexAdmin \
  cloudfunctions.admin run.admin artifactregistry.reader secretmanager.viewer \
  serviceusage.serviceUsageConsumer; do
  gcloud projects add-iam-policy-binding $PROJECT_ID --member "serviceAccount:$SA" \
    --role roles/$ROLE --condition None --quiet > /dev/null
done

# Функция работает под стандартным compute-аккаунтом, деплою нужно право его назначать
gcloud iam service-accounts add-iam-policy-binding \
  $PROJECT_NUMBER-compute@developer.gserviceaccount.com --project $PROJECT_ID \
  --member "serviceAccount:$SA" --role roles/iam.serviceAccountUser > /dev/null

gcloud iam workload-identity-pools create github --location global --project $PROJECT_ID
gcloud iam workload-identity-pools providers create-oidc gym-tracker \
  --location global --workload-identity-pool github --project $PROJECT_ID \
  --issuer-uri https://token.actions.githubusercontent.com \
  --attribute-mapping 'google.subject=assertion.sub,attribute.repository=assertion.repository' \
  --attribute-condition "assertion.repository == '$REPO' && assertion.ref == 'refs/heads/main'"

gcloud iam service-accounts add-iam-policy-binding $SA --project $PROJECT_ID \
  --member "principalSet://iam.googleapis.com/$POOL/attribute.repository/$REPO" \
  --role roles/iam.workloadIdentityUser > /dev/null

echo
echo "GCP_WIF_PROVIDER    = $POOL/providers/gym-tracker"
echo "GCP_SERVICE_ACCOUNT = $SA"
)
```

### 2. GitHub

Settings → Secrets and variables → Actions → вкладка **Variables** (не Secrets) →
New repository variable:

| Имя | Значение |
|---|---|
| `GCP_WIF_PROVIDER` | из вывода скрипта |
| `GCP_SERVICE_ACCOUNT` | из вывода скрипта |
| `OWNER_TELEGRAM_ID` | Telegram ID владельца, как в `functions/.env.gym-tracker-tg` |

## Если деплой упал

- `Permission ... denied` сразу после настройки — права применяются за несколько минут, перезапустить.
  Если повторяется, в тексте ошибки указано недостающее право: добавить роль аккаунту `github-deploy`.
- `could not set up cleanup policy` — см. риски в [stage-0-infra.md](stage-0-infra.md).
- Удаление функции или индекса требует подтверждения, поэтому в CI не проходит: сделать это вручную.
