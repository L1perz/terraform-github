# Управление GitHub через Terraform

Учебный проект создаёт публичный репозиторий devops-terraform-lab с README и Issues. Ветка main требует одного одобрения, которое сбрасывается при новом коммите. Второй аккаунт получает право push. Webhook подписан на issues и pull_request и выключен после проверки.

## Запуск

Нужны Terraform от 1.6 и доступ к GitHub. Скопируйте terraform.tfvars.example в terraform.tfvars и задайте логины владельца и рецензента, а также URL своего тестового HTTPS-обработчика. Передайте GITHUB_TOKEN в окружении. Для чтения защиты ветки у используемого OAuth-токена нужны права repo и read:org.

Перед созданием проверьте, что имя репозитория свободно. Для управления существующими ресурсами используйте исходный state или импорт.

    terraform init
    terraform fmt -check
    terraform validate
    terraform plan -out=lab.tfplan
    terraform show lab.tfplan

Проверьте план и примените его командой terraform apply lab.tfplan. Приглашение второго аккаунта нужно принять на GitHub. Включайте webhook только на время теста доставки и проверяйте изменения перед каждым apply.

    terraform state list
    terraform plan -detailed-exitcode

Код 0 означает отсутствие изменений, 2 указывает на необходимые изменения, 1 означает ошибку. Храните state, планы и файл со значениями переменных вне Git.
