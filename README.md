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
