# `Job`: отдельная задача

Публичные свойства объекта класса `axy\crontab\Job`:

* `minute`
* `hour`
* `dayOfMonth`
* `month`
* `dayOfWeek`
* `command`

`NULL` соответствует `*`.

```php
use axy\crontab\Job;

$job = new Job();

$job->minute = 3;
$job->hour = '2/4';
$job->command = 'script.php > /dev/null';

echo $job;
```

Вывод:

```
3 2/4 * * * script.php > /dev/null
```

### Создание из строки

```php
$job = Job::createFromString('0 0 10 * * script.php');

echo $job->dayOfMonth; // 10
echo $job->command; // script.php
```

### Проверка

```php
Job::check([int $timestamp]): bool
```

Возвращает `TRUE` если указанное время (по-умолчанию текущее) соответствует настройкам задачи.

```php
$job = Job::createFromString('0 5 * * * script.php');

$job->check(strtotime('2015-11-18 05:00:00')); // TRUE
$job->check(strtotime('2015-11-18 05:05:00')); // FALSE
```

Некоторые варианты crontab-выражений могут не работать.

