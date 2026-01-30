# Yasmina Mebel Website

Элитная мебель для вашего дома - официальный сайт Yasmina Mebel.

## Деплой на Netlify

### Метод 1: Через веб-интерфейс Netlify (Самый простой)

1. Зайдите на [netlify.com](https://www.netlify.com) и войдите в аккаунт (или создайте новый)
2. Нажмите "Add new site" > "Deploy manually"
3. Перетащите папку `yasmin-mebel` в окно браузера
4. Netlify автоматически опубликует ваш сайт и даст вам URL

### Метод 2: Через Netlify Drop

1. Откройте [app.netlify.com/drop](https://app.netlify.com/drop)
2. Перетащите папку проекта в браузер
3. Получите мгновенную ссылку на сайт

### Метод 3: Через Netlify CLI

```bash
# Установите Netlify CLI
npm install -g netlify-cli

# Войдите в аккаунт
netlify login

# Деплой сайта
cd yasmin-mebel
netlify deploy --prod
```

### Метод 4: Через Git и GitHub (Автоматическая интеграция)

1. Создайте новый репозиторий на GitHub
2. Загрузите файлы проекта:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```
3. На Netlify: "Add new site" > "Import an existing project"
4. Выберите GitHub и ваш репозиторий
5. Настройки публикации:
   - Build command: (оставьте пустым)
   - Publish directory: `.`
6. Нажмите "Deploy"

## Настройка собственного домена

После деплоя вы можете:
1. Использовать бесплатный поддомен Netlify (например: `yasmina-mebel.netlify.app`)
2. Подключить собственный домен в разделе "Domain settings"

## Структура проекта

```
yasmin-mebel/
├── index.html          # Главная страница
├── mebel.css          # Дополнительные стили (если есть)
├── netlify.toml       # Конфигурация Netlify
├── README.md          # Этот файл
└── [изображения]      # Все изображения сайта
```

## Контакты

- **Telegram:** [@YasminMebelll](https://t.me/YasminMebelll)
- **Instagram:** [@mebel_yasmin_jomiy](https://www.instagram.com/mebel_yasmin_jomiy)
- **Телефон:** +998 99 845 75 35

---

© 2016 Yasmina Mebel. Все права защищены.
