# `JobList`: список задач

### Добавить задачу в список

Конструктор:

```php
JobList::__construct([mixed $jobs]);
```

`$jobs` может быть другим `JobList` (тогда его задачи копируются) или массивом задач, для каждой из которых будет вызван `append()` (см. ниже).

Добавить задачу в список:

```php
JobList::append($job);
```

`$job` может быть экземпляром [Job](Job) или строкой.

```php
$list->append('* * * * * rm -rf /');
```

### Проверка

```php
$list->check($time);
```

Возвращает список задач (экземпляры `Job`), которые соответствуют указанному (текущему по умолчанию) времени.

### Получить содержимое для crontab-файла

```php
echo $list->getConent();
```

Возвращает строку со списком задач, которые можно вставить в crontab.

### Создание из файла

Статические методы:

```php
JobList::createFromFile(string $filename): JobList
JobList::createFromContent(string $content): JobList
```

Пример файла:

```php
# This is top comment
#
# m h dom m dow

* * * * * reboot
0 0 * * * shutdown
```

Загрузка:

```php
$list = JobList::createFromFile('crontab.txt');
echo count($list); // 2
foreach ($list as $job) {
    echo $job->command.PHP_EOL;
}
```

Вывод:

```php
reboot
shutdown
```

### Интерфейсы

Класс реализует `Countable` (количество задач) и `IteratorAggregate` (перебор списка задач).
