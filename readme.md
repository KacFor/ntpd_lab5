# NOWOCZESNE TECHNOLOGIE PRZETWARZANIA DANYCH

Cel ćwiczenia:
Celem ćwiczenia jest wdrożenie modelu ML na Google Cloud Run / Render.com; Porównanie zalet i wad wdrożeń serverless vs własny serwer.

---

# Wdrożenie na Google Cloud Run (Artifact Registry)

Konfiguracja narzędzia gcloud:
```
gcloud init
gcloud auth login
gcloud config set project ntpd-lab5
gcloud services enable artifactregistry.googleapis.com
gcloud services enable run.googleapis.com
```

Utworzenie repozytorium w Artifact Registry:
```
gcloud artifacts repositories create wine-ml-repo --repository-format=docker --location=europe-central2
gcloud auth configure-docker europe-central2-docker.pkg.dev
```

Budowanie i wypchnięcie obrazu Docker:
```
docker build -t europe-central2-docker.pkg.dev/ntpd-lab5/wine-ml-repo/wine-ml-app:v1 .
docker push europe-central2-docker.pkg.dev/ntpd-lab5/wine-ml-repo/wine-ml-app:v1
```

Wdrożenie usługi na Cloud Run:
```
gcloud run deploy wine-ml-app --image europe-central2-docker.pkg.dev/ntpd-lab5/wine-ml-repo/wine-ml-app:v1 --platform managed --region europe-central2 --allow-unauthenticated --set-env-vars APP_VERSION=v1,MODEL_NAME=wine-classifier
```

Potwierdzenie wdrożenia aplikacji:

![Wdrożona aplikacja](images/1.png)

Testowanie endpointu `/predict` przy użyciu cURL:
```
curl -X POST https://wine-ml-app-xxxxx.a.run.app/predict -H "Content-Type: application/json" -d "{\"features\": [13.2, 1.78, 2.14, 11.2, 100, 2.65, 2.76, 0.26, 1.28, 4.38, 1.05, 3.4, 1050]}"
```

![Test predykcji](images/3.png)

---

# Obsługa zmiennych środowiskowych

Aplikacja korzysta ze zmiennych środowiskowych `APP_VERSION` oraz `MODEL_NAME`, które są ustawiane w konfiguracji usługi Cloud Run (flaga `--set-env-vars`) lub w Render w sekcji Environment. Zmienne są odczytywane w kodzie poprzez `os.environ.get()`, dzięki czemu wartości nie są zaszyte w kodzie aplikacji. Wartości zmiennych są zwracane przez endpoint `/info` oraz `/`, co pozwala potwierdzić ich poprawne odczytanie.

Aktualizacja zmiennej środowiskowej bez ponownego budowania obrazu:
```
gcloud run services update wine-ml-app --region europe-central2 --update-env-vars APP_VERSION=v2
```

![Zmiana wersji](images/2.png)

---

# Porównanie wdrożeń serverless vs własny serwer

| Aspekt | Serverless (Cloud Run / Render) | Własny serwer |
|---|---|---|
| Konfiguracja infrastruktury | Brak - dostawca zarządza serwerami | Wymagana ręczna konfiguracja systemu i sieci |
| Skalowanie | Automatyczne w zależności od ruchu | Ręczne lub własna konfiguracja load balancera |
| Koszt | Płatność za rzeczywiste użycie | Stały koszt utrzymania serwera |
| Czas wdrożenia | Krótki - wystarczy obraz Docker | Dłuższy - konfiguracja środowiska i zależności |
| Kontrola nad środowiskiem | Ograniczona przez dostawcę | Pełna kontrola nad systemem |
| Cold start | Występuje opóźnienie przy pierwszym żądaniu | Brak cold startu |
| Limity zasobów | Narzucone przez dostawcę (CPU, RAM, timeout) | Zależne od posiadanego sprzętu |
| Bezpieczeństwo | Zarządzane przez dostawcę | Pełna odpowiedzialność użytkownika |
| Monitoring i logi | Wbudowane narzędzia dostawcy | Wymagana własna konfiguracja |
| Dostępność | Wysoka dzięki infrastrukturze dostawcy | Zależna od własnej konfiguracji |