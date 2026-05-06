## 📁 ÉTAPE 1: Copier les fichiers depuis Téléchargements
```powershell
# Aller dans le dossier où se trouve main.tf
cd C:\terraform-luxfunds

# Créer le dossier data
New-Item -ItemType Directory -Path ".\csv_datas" -Force

# Copier les 4 fichiers depuis Téléchargements
PS C:\terraform-luxfunds> Copy-Item "$env:USERPROFILE\Downloads\Fonds d'investissement luxembourgeois.csv" -Destination ".\csv_datas\funds.csv"
PS C:\terraform-luxfunds> Copy-Item "$env:USERPROFILE\Downloads\Holdings (composition des fonds).csv" -Destination ".\csv_datas\holdings.csv"
PS C:\terraform-luxfunds> Copy-Item "$env:USERPROFILE\Downloads\Performance financière.csv" -Destination ".\csv_datas\performance.csv"
PS C:\terraform-luxfunds> Copy-Item "$env:USERPROFILE\Downloads\Scores ESG et notations.csv" -Destination ".\csv_datas\esg_scores.csv"

# Vérifier que les fichiers sont bien copiés
Write-Host "=== FICHIERS COPIÉS ===" -ForegroundColor Green
Get-ChildItem .\csv_datas\ | Select-Object Name, @{Name="Size";Expression={"{0:N0} bytes" -f $_.Length}}
```
## creation du fichier output.tf
```powershell
@'
# ============================================
# outputs.tf - CE QU'ON VEUT RÉCUPÉRER
# ============================================

output "bucket_name" {
  description = "Nom du bucket créé"
  value       = google_storage_bucket.data_lake.name
}

output "bigquery_datasets" {
  description = "Datasets BigQuery créés"
  value = {
    raw     = google_bigquery_dataset.raw.dataset_id
    staging = google_bigquery_dataset.staging.dataset_id
    marts   = google_bigquery_dataset.marts.dataset_id
  }
}

output "dbt_service_account_email" {
  description = "Email du service account dbt"
  value       = google_service_account.dbt.email
}

output "dbt_service_account_key" {
  description = "Clé JSON du service account"
  value       = base64decode(google_service_account_key.dbt_key.private_key)
  sensitive   = true
}
'@ | Out-File -FilePath "outputs.tf" -Encoding utf8
```
## 🚀 ÉTAPE 5: Lancer Terraform
```powershell
# 1. Initialiser Terraform (télécharge les plugins)
Write-Host "`n=== 1. TERRAFORM INIT ===" -ForegroundColor Cyan
terraform init

# 2. Voir ce qui va être créé
Write-Host "`n=== 2. TERRAFORM PLAN ===" -ForegroundColor Cyan
terraform plan

# 3. Appliquer (créer toute l'infrastructure)
Write-Host "`n=== 3. TERRAFORM APPLY ===" -ForegroundColor Cyan
terraform apply -auto-approve
```

## gestion des erreurs
* 412 - uniformBucketLevelAccess	La policy GCP impose un accès uniforme au bucket
``` powershell
# Bucket Storage
resource "google_storage_bucket" "data_lake" {
  name          = "${var.bucket_name}-${var.project_id}"
  location      = var.region
  storage_class = "STANDARD"
  force_destroy = true
  uniform_bucket_level_access = true
  versioning {
    enabled = true
  }
```
### 📊 RÉSUMÉ DES CORRECTIONS

| Erreur | Cause | Correction |
|--------|-------|------------|
| **412 - uniformBucketLevelAccess** | La policy GCP impose un accès uniforme au bucket | Ajouté `uniform_bucket_level_access = true` |
| **400 - Key creation not allowed** | Une policy organisation empêche Terraform de créer des clés | Utilisation de `null_resource` avec commande `gcloud` |

###📍 CORRECTION 1: Ligne 34 (Bucket Storage) au niveau du fichier main.tf
 **Avant (erreur) :**
```hcl
resource "google_storage_bucket" "data_lake" {
  name          = "${var.bucket_name}-${var.project_id}"
  location      = var.region
  storage_class = "STANDARD"
  force_destroy = true
  
  versioning {
    enabled = true
  }
  # ← manquait uniform_bucket_level_access
```
**Après (corrigé) :**
```hcl
resource "google_storage_bucket" "data_lake" {
  name          = "${var.bucket_name}-${var.project_id}"
  location      = var.region
  storage_class = "STANDARD"
  force_destroy = true
  
  # ⬇️⬇️⬇️ LIGNE AJOUTÉE ⬇️⬇️⬇️
  uniform_bucket_level_access = true
  
  versioning {
    enabled = true
  }
```
### 📍 CORRECTION 2: Lignes 207-210 (Génération de la clé)
**avant erreur**
```hcl
# 14. GÉNÉRER LA CLÉ JSON POUR DBT
# --------------------------------
resource "google_service_account_key" "dbt_key" {
  service_account_id = google_service_account.dbt.name
}
```
**apres erreur(correction)**
```hcl
# 14. GÉNÉRER LA CLÉ JSON POUR DBT (via gcloud command)
# -------------------------------------------------------
resource "null_resource" "generate_dbt_key" {
  provisioner "local-exec" {
    command = "gcloud iam service-accounts keys create dbt-sa-key.json --iam-account=${google_service_account.dbt.email} --project=${var.project_id}"
  }
  
  depends_on = [google_service_account.dbt]
}
```
Et il faut aussi ajouter le provider null en haut du fichier (dans la section required_providers)
```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
    # ⬇️⬇️⬇️ LIGNE AJOUTÉE ⬇️⬇️⬇️
    null = {
      source  = "hashicorp/null"
      version = "~> 3.0"
    }
  }
}
```
### 🔍 Vérification rapide
```powershell
# Chercher les corrections dans votre fichier
Write-Host "=== Vérification des corrections ===" -ForegroundColor Cyan

# Vérifier uniform_bucket_level_access
if (Select-String -Path "main.tf" -Pattern "uniform_bucket_level_access" -Quiet) {
    Write-Host "✅ CORRECTION 1 OK: uniform_bucket_level_access trouvé" -ForegroundColor Green
} else {
    Write-Host "❌ CORRECTION 1 MANQUANTE: Ajoutez uniform_bucket_level_access = true" -ForegroundColor Red
}

# Vérifier null_resource
if (Select-String -Path "main.tf" -Pattern "null_resource" -Quiet) {
    Write-Host "✅ CORRECTION 2 OK: null_resource trouvé" -ForegroundColor Green
} else {
    Write-Host "❌ CORRECTION 2 MANQUANTE: Remplacez google_service_account_key par null_resource" -ForegroundColor Red
}
```
## 🔧 Solution: Utiliser le bon projet
```powershell
# 1. Vérifier quel projet est actif
gcloud config get-value project

# 2. Changer de projet (utiliser celui de Terraform)
gcloud config set project lux-invest-anal25

# 3. Vérifier que le changement a fonctionné
gcloud config get-value project
```


