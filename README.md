# Git — шпаргалка

Собрал сюда всё, что узнал про Git. Буду дополнять по мере изучения.

---

## Начало работы

Сначала нужно представиться гиту — это делается один раз:
```bash
git config --global user.name "Имя"
git config --global user.email "твой@email.com"
```

Создать новый репозиторий в папке:
```bash
git init
```

---

## Базовые команды
```bash
git status              # посмотреть что изменилось
git add .               # добавить все файлы
git add index.html      # или конкретный файл
git commit -m "текст"   # сохранить изменения
git log --oneline       # история коммитов
```

---

## Ветки
```bash
git branch                      # список веток
git checkout -b new-feature     # создать и переключиться
git merge new-feature           # влить ветку в текущую
git branch -d new-feature       # удалить ветку
```

---

## GitHub
```bash
git remote add origin https://github.com/ИМЯ/ПРОЕКТ.git
git push -u origin main
git pull
git clone https://...
```

---

## Отмена изменений
```bash
git restore index.html       # отменить изменения в файле
git reset --soft HEAD~1      # отменить последний коммит
git reset --hard HEAD~1      # отменить коммит + изменения
```
