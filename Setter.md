# `Setter`

```php
use axy\crontab\Setter;

$setter = Setter::getSystemInstance();
echo $setter->get();
```

Возвращает содержимое crontab-файла для текущего пользователя.

Или другого пользователя (нужны права root):

```php
echo $setter->get('root');
```

Установка содержимого crontab.
Полностью затирает текущее содержимое:

```php
$setter->set('* * * * * command');
```

Для другого пользователя:

```php
$setter->set('* * * * * command', 'git');
```
