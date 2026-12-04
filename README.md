# Terraform GitHub Lab

Управление репозиторием devops-terraform-lab через Terraform.

## Быстрый старт

1. Скопируйте пример переменных:
   cp terraform.tfvars.example terraform.tfvars
2. Заполните свои значения в terraform.tfvars
3. Настройте токен GitHub (см. методичку)
4. Инициализация и применение:
   terraform init
   terraform plan -out=lab.tfplan
   terraform apply lab.tfplan
