Часто задаваемые вопросы по работе виджета

<details>
<summary>Как скрыть стоимость доставки от покупателя?</summary>
Можно скрыть стоимость доставки от покупателя, если не указывать параметры from и goods - в таком случае стоимость доставки отображаться для клиента не будет. 

При этом для параметра canChoose версиях 3.+, в отличие от 2.0, можно оставить значение true, будут отображены оба способа доставки, но без стоимости.
</details>

<details>
<summary>Как активировать тестовый режим в виджете 3.0?</summary>
Тестовые ключи размещены в [документации](https://api-docs.cdek.ru/29923849.html)

Для работы с тестовыми ключами необходимо на 11 строке [service.php](https://github.com/cdek-it/widget/blob/main/dist/service.php#L11) дописать еще одним параметром адрес тестовой среды 'https://api.edu.cdek.ru/v2', поскольку по умолчанию service.php работает с [боевой средой](https://github.com/cdek-it/widget/blob/main/dist/service.php#L37)

Визуально это выглядит следующим образом:
```php
<?php
 
$service = new service(
/**
 Вставьте свой аккаунт\идентификатор для интеграции
 Put your account for integration here
*/ 'cdek-login',
/**
 Вставьте свой пароль для интеграции
 Put your password for integration here
*/ 'cdek-pass',
'https://api.edu.cdek.ru/v2');
$service->process($_GET, file_get_contents('php://input'));
```
</details>

<details>
<summary>Не загружается карта с виджетом, в консоли ошибка Service Error SyntaxError: Unexpected token <</summary>
Ошибка наблюдается из-за того, что файл (service.php) отдается текстом, а не выполняется самим php. Необходимо выполнить донастройку сервера.
Подключение service.php является обязательным условием, так как версии виджета 3.+ работают на протоколе интеграции v2.0, для работы с этим сервисом авторизация обязательна.

![image](https://github.com/cdek-it/widget/assets/25276845/3a7fb04a-e3bc-4044-81a2-9cc702ace8f9)
</details>

<details>
<summary>У вас вышло обновление, почему на моем сайте его нет?</summary>
При публикации обновлений они подтягиваются в течение недели. Это связано с тем, что данные кэшируются на одну неделю.
</details>

<details>
<summary>Не удаётся посчитать стоимость доставки "до двери"</summary>
Необходимо проверить, что в объявлении виджета тарифы указаны корректно для своих режимов. Т.е. в tariffs.office должны быть указаны тарифы "до склада", а в tariffs.door "до двери":

```js
tariffs: {
   office: [234, 136, 138],
   door: [233, 137, 139],
}
```

![image](https://github.com/cdek-it/widget/assets/25276845/32dba254-8c80-4e0d-8b6f-83ad601bb27e)

</details>