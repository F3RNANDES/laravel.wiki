Para criar o model e a migration do model use o comando abaixo:

`docker exec -it gic_app php artisan make:model NomeDoModel -m`

Para rodar a migration (criar as tabelas no banco) use o comando abaixo:

`docker exec -it gic_app php artisan migrate`

Para apagar todas as tabelas e criar novamente, use o comando abixo:

`docker exex -it gic_app php artisan migrate:fresh`

Para cirar um controller use o comando abaixo:

`docker exec -it gic_app php artisan make:controller NomeController --resource`

As views (páginas) estão dentro do diretório `resources/views`, dotas as views que forem criadas, devem ser criadas a partir desse diretório.

Documentação do blade template [Blade template](https://laravel.com/docs/8.x/blade)
