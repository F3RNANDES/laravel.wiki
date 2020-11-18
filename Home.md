Para criar o model e a migration do model use o comando abaixo:

`docker exec -it **gic_app** php artisan make:model NomeDoModel -m`

Para rodar a migration (criar as tabelas no banco) use o comando abaixo:

`docker exec -it **gic_app** php artisan migrate`

Para apagar todas as tabelas e criar novamente, use o comando abixo:

`docker exex -it **gic_app** php artisan migrate:fresh`
