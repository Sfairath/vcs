## Репозиторий для выполнения домашних заданий по модулю "Системы контроля версий"
### В файле terraform/.gitignore будут проигнорированы
1. Все файлы внутри каталога .terraform/
2. Все файлы, содержащие "tfstate"
3. Файлы **crash.log** и содержащие любые символы между **crash.** и **.log**
4. Файлы, заканчивающиеся на **.tfvars** и **.tfvars.json**
5. Файлы **override.tf** и **override.tf.json**, а так же заканчивающиеся на **_override.tf** и **_override.tf.json**
6. Файлы **.terraform.tfstate.lock.info**
7. Файлы, содержащие конфиги для terraform CLI (**.terraformrc** и **terraform.rc**)