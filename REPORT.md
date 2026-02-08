# Отчёт по лабораторной работе 5: Git Advanced Workshop


[Репозиторий, в котором проводилась работа](https://github.com/THEAM57/git-practice)

## Введение

После того как мы создали новый пустой репозиторий мы клонируем его командой git clone:
```
git clone git@github.com:THEAM57/git-practice.git
```

Создаем новый txt файл, коммитим и отправляем его на удаленный репозиторий.
```
git add example.txt
git commit -m "File added example.txt"
git push origin main
```

Создаем новую ветку и переключаемся на нее.
```
git branch feature-branch
git checkout feature-branch
```
Изменяем файл по тз, сохраняем изменения, и мерджим с основной веткой.
```
git merge feature-branch
git push origin main
```

## Работа с ветками
Создаем новый файл book.txt и вносим туда две главы какого либо текста

Создаем ветки feature-login
```
git branch feature-login
git checkout feature-login
```
![](pics/1.png)

Редактируем файл book.txt, коммитим и отправляем на удаленный репозиторий

![](pics/3.png)

Отправляем на удаленный репозиторий. 
```
git push origin feature-login
```


## Моделирование и разрешение конфликта
В ходе работы был имитирован конфликт, возникающий при одновременном редактировании одних и тех же строк в разных ветках.

В ветке main было изменяем название книги и Главу 2.

В ветке feature-login изменяем Главу 2 (по другому).
![](pics/4.png)

При попытке слияния возник конфликт в файле `book.txt`

![](pics/5.png)

Решаем конфликт, мерджим ветки и делаем коммит.

```
git add book.txt
git commit -m "Resolved conflict in chapter 2"
git push origin main
```
![](pics/2.png)

## Автоматизация проверки формата

Создаем файл check_format.sh:
![](pics/6.png)

Настройка: Скрипт помещен в `.git/hooks/pre-commit` и сделан исполняемым командой:
```
chmod +x.
```
Результат: Теперь Git блокирует коммит, если файлы не соответствуют заданному формату:
![](pics/7.png)



## Использование Git Flow в проекте

Устанавливаем Git Flow:
```
brew install git-flow-avh
```
Создаем ветку develop и другие настройки:

![](pics/9.png)

Создаем фичу:
```
git flow feature start task-management
```
Создаем файл task_manager.py в котором создаем функцию управления задачами (имитацию).

Делаем коммит:
![](pics/8.png)

Завершаем фичу:
```
git flow feature finish task-management
```

Создаем релиз
```
git flow release start v1.0.0
echo "v1.0.0" > version.txt
git flow release finish v1.0.0
```
![](pics/10.png)

Делаем хотфикс:
![](pics/11.png)

Коммитим изменения:
```
git push -u origin develop
git push origin main
git push --tags
```

## Выводы

В ходе лабораторной работы успешно освоены продвинутые техники работы с Git
- **Конфликт-менеджмент** - отработаны навыки разрешения merge-конфликтов
- **Git Hooks** - реализована автоматическая проверка формата файлов при коммите
- **Git Flow** - внедрена профессиональная методология управления ветками
- **Версионирование** - настроено версионирование через теги

