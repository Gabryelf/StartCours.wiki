# 🎯 Руководство по третьему уроку: Навигация и Темная тема

## 📋 Содержание
- [🎯 Цели урока](#-цели-урока)
- [🛠️ Подготовка файлов](#️-подготовка-файлов)
- [📁 Структура проекта](#-структура-проекта)
- [🚀 Шаг 1: Создаем главную страницу](#-шаг-1-создаем-главную-страницу)
- [🎨 Шаг 2: Создаем общие стили](#-шаг-2-создаем-общие-стили)
- [⚡ Шаг 3: Пишем JavaScript для темы](#-шаг-3-пишем-javascript-для-темы)
- [🔗 Шаг 4: Создаем страницу "О проекте"](#-шаг-4-создаем-страницу-о-проекте)
- [🖼️ Шаг 5: Создаем страницу "Галерея"](#️-шаг-5-создаем-страницу-галерея)
- [✅ Шаг 6: Тестирование и отладка](#-шаг-6-тестирование-и-отладка)
- [💡 Советы и подсказки](#-советы-и-подсказки)
- [🔧 Дополнительные задания](#-дополнительные-задания)

---

## 🎯 Цели урока

### Что изучаем:
1. **Создание многостраничного сайта** - связываем несколько HTML файлов
2. **Навигация между страницами** - меню, которое работает на всех страницах
3. **Темная тема** - реализация переключения между светлой и темной темами
4. **LocalStorage** - сохранение выбора пользователя
5. **Активные ссылки** - подсветка текущей страницы в меню

### Почему это важно:
- **Многостраничность** - большинство реальных сайтов состоят из нескольких страниц
- **Пользовательский опыт** - темная тема полезна для глаз и популярна у пользователей
- **Сохраняемость** - пользователь хочет, чтобы сайт помнил его выбор
- **Профессионализм** - эти функции встречаются на большинстве современных сайтов

---

## 🛠️ Подготовка файлов

### Перед началом работы:
1. **Создайте новую папку** для проекта третьего урока
2. **Откройте редактор кода** (VS Code, Sublime Text, Notepad++)
3. **Создайте 5 файлов** в папке:

```
урок-3-навигация/
├── index.html      # Главная страница
├── about.html      # Страница "О проекте"
├── gallery.html    # Страница "Галерея"
├── style.css       # Стили для всех страниц
└── script.js       # JavaScript код
```

**Важно:** Все файлы должны быть в одной папке! Это нужно для того, чтобы ссылки между страницами работали правильно.

---

## 📁 Структура проекта

### Объяснение структуры:
```
проект/
├── index.html      ← Точка входа, главная страница
├── about.html      ← Вторая страница с информацией
├── gallery.html    ← Третья страница с примерами
├── style.css       ← ОДИН файл стилей для ВСЕХ страниц
└── script.js       ← ОДИН скрипт для ВСЕХ страниц
```

**Почему так?**
- **Простота** - один CSS файл легче поддерживать
- **Единообразие** - все страницы выглядят одинаково
- **Эффективность** - браузер кэширует один файл для всех страниц
- **Обучение** - проще понять, как все связано

---

## 🚀 Шаг 1: Создаем главную страницу (index.html)

### Что делаем:
Создаем базовую структуру главной страницы с навигацией и контентом.

### Код с комментариями:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <!-- 1. Кодировка и настройки -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebDev School - Главная</title>
    
    <!-- 2. Подключаем Font Awesome для иконок -->
    <!-- ВАЖНО: Это внешняя библиотека, нужна для красивых иконок -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- 3. Подключаем НАШИ стили -->
    <!-- ВАЖНО: Файл style.css должен быть в той же папке -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- 4. Навигация - будет на ВСЕХ страницах -->
    <nav class="navbar">
        <div class="nav-container">
            <!-- Логотип с иконкой -->
            <a href="index.html" class="logo">
                <i class="fas fa-code"></i> WebDev School
            </a>
            
            <!-- Меню ссылок -->
            <ul class="nav-menu">
                <!-- ВАЖНО: href указывает на файл в той же папке -->
                <li><a href="index.html" class="nav-link active">
                    <i class="fas fa-home"></i> Главная
                </a></li>
                <li><a href="about.html" class="nav-link">
                    <i class="fas fa-info-circle"></i> О проекте
                </a></li>
                <li><a href="gallery.html" class="nav-link">
                    <i class="fas fa-images"></i> Галерея
                </a></li>
            </ul>
            
            <!-- 5. Кнопка переключения темы -->
            <!-- ВАЖНО: id="theme-toggle" нужен для JavaScript -->
            <button id="theme-toggle" class="theme-btn">
                <i class="fas fa-moon"></i> Тёмная тема
            </button>
        </div>
    </nav>
    
    <!-- 6. Основное содержимое страницы -->
    <main class="main-content">
        <div class="container">
            <h1>Добро пожаловать в WebDev School!</h1>
            
            <!-- Здесь будет контент страницы -->
            <p>Начните изучать веб-разработку с нами!</p>
        </div>
    </main>
    
    <!-- 7. Подвал -->
    <footer class="footer">
        <div class="footer-content">
            <p>© 2023 WebDev School</p>
        </div>
    </footer>
    
    <!-- 8. Подключаем JavaScript -->
    <!-- ВАЖНО: Скрипт подключается В КОНЦЕ, чтобы страница загрузилась быстрее -->
    <script src="script.js"></script>
</body>
</html>
```

### Ключевые моменты:

1. **Мета-теги**: `charset="UTF-8"` для русских букв, `viewport` для мобильных
2. **Font Awesome**: Подключаем для иконок (дом, информация, картинки)
3. **Навигация**: Ссылки на другие HTML файлы в той же папке
4. **Кнопка темы**: `id="theme-toggle"` - уникальный идентификатор для JavaScript
5. **Скрипт в конце**: Браузер сначала загрузит страницу, потом скрипт

---

## 🎨 Шаг 2: Создаем общие стили (style.css)

### Что делаем:
Создаем CSS файл, который будет работать для всех страниц. Вводим систему переменных для тем.

### Код с комментариями:

```css
/* ============================= */
/* 1. ПЕРЕМЕННЫЕ ДЛЯ ТЕМ */
/* ============================= */

/* Светлая тема (по умолчанию) */
:root {
    --bg-color: #f8f9fa;          /* Цвет фона страницы */
    --text-color: #333333;        /* Цвет текста */
    --container-bg: #ffffff;      /* Цвет контейнеров */
    --nav-bg: #ffffff;            /* Цвет навигации */
    --primary-color: #4a6fa5;     /* Основной цвет (синий) */
    --border-color: #e0e0e0;      /* Цвет рамок */
    --shadow-color: rgba(0, 0, 0, 0.1); /* Цвет теней */
}

/* Тёмная тема (применяется классом .dark-theme) */
.dark-theme {
    --bg-color: #1a1a1a;          /* Тёмный фон */
    --text-color: #f0f0f0;        /* Светлый текст */
    --container-bg: #2d2d2d;      /* Тёмные контейнеры */
    --nav-bg: #2d2d2d;            /* Тёмная навигация */
    --primary-color: #6d9de4;     /* Более яркий синий */
    --border-color: #444444;      /* Тёмные рамки */
    --shadow-color: rgba(0, 0, 0, 0.3); /* Более тёмные тени */
}

/* ============================= */
/* 2. БАЗОВЫЕ СТИЛИ */
/* ============================= */

/* Сбрасываем отступы и включаем border-box */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box; /* width включает padding и border */
}

/* Стили для body */
body {
    font-family: 'Arial', sans-serif;
    background-color: var(--bg-color);      /* Используем переменную */
    color: var(--text-color);               /* Используем переменную */
    line-height: 1.6;                       /* Межстрочный интервал */
    transition: background-color 0.3s, color 0.3s; /* Плавный переход */
    min-height: 100vh;                      /* Минимальная высота = экран */
    display: flex;
    flex-direction: column;                 /* Растягиваем на весь экран */
}

/* ============================= */
/* 3. НАВИГАЦИЯ */
/* ============================= */

.navbar {
    background-color: var(--nav-bg);
    padding: 1rem 2rem;                     /* 1rem = 16px сверху-снизу, 2rem = 32px слева-справа */
    box-shadow: 0 2px 10px var(--shadow-color);
    position: sticky;                       /* Липкая навигация */
    top: 0;                                 /* Прилипает к верху */
    z-index: 1000;                          /* Поверх других элементов */
}

.nav-container {
    max-width: 1200px;                      /* Ограничиваем ширину */
    margin: 0 auto;                         /* Центрируем */
    display: flex;
    justify-content: space-between;         /* Лого слева, меню справа */
    align-items: center;                    /* Выравниваем по центру */
}

/* Логотип */
.logo {
    font-size: 1.5rem;                      /* 1.5 × 16px = 24px */
    font-weight: bold;
    color: var(--text-color);
    text-decoration: none;                  /* Убираем подчеркивание */
    display: flex;
    align-items: center;
    gap: 0.5rem;                            /* Расстояние между иконкой и текстом */
}

.logo i {
    color: var(--primary-color);            /* Иконка основного цвета */
}

/* Меню навигации */
.nav-menu {
    display: flex;
    list-style: none;                       /* Убираем точки у списка */
    gap: 1.5rem;                            /* Расстояние между пунктами */
}

.nav-link {
    color: var(--text-color);
    text-decoration: none;
    padding: 0.5rem 1rem;                   /* Отступы внутри ссылки */
    border-radius: 5px;                     /* Скругленные углы */
    transition: all 0.3s;                   /* Плавный переход при наведении */
}

.nav-link:hover {
    background-color: var(--primary-color); /* При наведении меняем фон */
    color: white;                           /* И цвет текста */
}

.nav-link.active {
    background-color: var(--primary-color); /* Активная страница */
    color: white;
}

/* ============================= */
/* 4. КНОПКА ТЕМЫ */
/* ============================= */

.theme-btn {
    background-color: var(--primary-color);
    color: white;
    border: none;                           /* Убираем стандартную рамку */
    padding: 0.5rem 1rem;
    border-radius: 5px;
    cursor: pointer;                        /* Курсор-рука при наведении */
    font-size: 1rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;                            /* Расстояние между иконкой и текстом */
}

.theme-btn:hover {
    opacity: 0.9;                           /* Легкое затемнение при наведении */
}

/* ============================= */
/* 5. ОСНОВНОЙ КОНТЕНТ */
/* ============================= */

.main-content {
    flex: 1;                                /* Занимает всё доступное пространство */
    padding: 2rem;
    max-width: 1200px;
    margin: 0 auto;                         /* Центрируем */
    width: 100%;
}

.container {
    background-color: var(--container-bg);
    border-radius: 10px;
    padding: 2rem;
    box-shadow: 0 4px 20px var(--shadow-color);
    border: 1px solid var(--border-color);
}

/* Заголовки */
h1 {
    color: var(--primary-color);
    margin-bottom: 1.5rem;
}

/* ============================= */
/* 6. ПОДВАЛ */
/* ============================= */

.footer {
    background-color: var(--nav-bg);        /* Такой же как навигация */
    color: var(--text-color);
    padding: 2rem;
    text-align: center;
    margin-top: auto;                       /* Прижимаем к низу */
}

/* ============================= */
/* 7. АДАПТИВНОСТЬ */
/* ============================= */

@media (max-width: 768px) {
    /* На мобильных меняем навигацию */
    .nav-container {
        flex-direction: column;             /* Вертикальное расположение */
        gap: 1rem;                          /* Отступ между элементами */
    }
    
    .nav-menu {
        flex-direction: column;             /* Пункты меню в колонку */
        text-align: center;
    }
    
    .main-content {
        padding: 1rem;                      /* Меньшие отступы */
    }
}

@media (max-width: 480px) {
    /* На очень маленьких экранах */
    .navbar {
        padding: 1rem;                      /* Еще меньше отступов */
    }
    
    .theme-btn span {
        display: none;                      /* Скрываем текст на кнопке */
    }
    
    .theme-btn {
        padding: 0.5rem;                    /* Только иконка */
    }
}
```

### Почему именно так:

1. **CSS переменные**: Позволяют легко менять всю цветовую схему
2. **Flexbox**: Современный и простой способ верстки
3. **Rem вместо px**: Относительные единицы лучше для адаптивности
4. **Sticky navbar**: Навигация следует за пользователем
5. **Media queries**: Делаем сайт адаптивным

---

## ⚡ Шаг 3: Пишем JavaScript для темы (script.js)

### Что делаем:
Создаем скрипт, который:
1. Переключает тему при клике на кнопку
2. Сохраняет выбор в localStorage
3. Загружает сохраненную тему при загрузке страницы
4. Подсвечивает активную страницу

### Код с комментариями:

```javascript
// ============================================
// СКРИПТ ДЛЯ ПЕРЕКЛЮЧЕНИЯ ТЕМЫ И НАВИГАЦИИ
// ============================================

// Ждем, когда весь HTML загрузится
// ВАЖНО: Без этого скрипт может не найти элементы на странице
document.addEventListener('DOMContentLoaded', function() {
    
    // ============================================
    // 1. ПЕРЕКЛЮЧЕНИЕ ТЕМЫ
    // ============================================
    
    // Находим кнопку переключения темы по её id
    const themeToggle = document.getElementById('theme-toggle');
    
    // Функция для получения сохраненной темы из localStorage
    function getSavedTheme() {
        // localStorage.getItem('theme') - получаем значение по ключу 'theme'
        // || 'light' - если значение null или undefined, используем 'light'
        return localStorage.getItem('theme') || 'light';
    }
    
    // Функция применения темы к странице
    function applyTheme(theme) {
        if (theme === 'dark') {
            // Добавляем класс .dark-theme к тегу <body>
            document.body.classList.add('dark-theme');
            // Обновляем кнопку для темной темы
            updateThemeButton('dark');
        } else {
            // Убираем класс .dark-theme с тега <body>
            document.body.classList.remove('dark-theme');
            // Обновляем кнопку для светлой темы
            updateThemeButton('light');
        }
    }
    
    // Функция обновления кнопки темы
    function updateThemeButton(theme) {
        // Если кнопки нет на странице, выходим из функции
        if (!themeToggle) return;
        
        if (theme === 'dark') {
            // Для темной темы: иконка солнца, текст "Светлая тема"
            themeToggle.innerHTML = '<i class="fas fa-sun"></i> Светлая тема';
        } else {
            // Для светлой темы: иконка луны, текст "Тёмная тема"
            themeToggle.innerHTML = '<i class="fas fa-moon"></i> Тёмная тема';
        }
    }
    
    // Функция переключения темы
    function toggleTheme() {
        // Проверяем, есть ли у body класс .dark-theme
        const isDarkTheme = document.body.classList.contains('dark-theme');
        
        if (isDarkTheme) {
            // Если сейчас темная тема, включаем светлую
            applyTheme('light');
            // Сохраняем выбор в localStorage
            localStorage.setItem('theme', 'light');
        } else {
            // Если сейчас светлая тема, включаем темную
            applyTheme('dark');
            // Сохраняем выбор в localStorage
            localStorage.setItem('theme', 'dark');
        }
    }
    
    // ============================================
    // 2. ПОДСВЕТКА АКТИВНОЙ СТРАНИЦЫ
    // ============================================
    
    // Функция для подсветки текущей страницы в меню
    function highlightActivePage() {
        // Находим ВСЕ ссылки с классом .nav-link
        const navLinks = document.querySelectorAll('.nav-link');
        
        // Получаем имя текущего файла
        // window.location.pathname - путь к файлу (например: "/index.html")
        // .split('/').pop() - разделяем по "/" и берем последнюю часть
        const currentPage = window.location.pathname.split('/').pop();
        
        // Перебираем все ссылки меню
        navLinks.forEach(link => {
            // Получаем имя файла из атрибута href ссылки
            const linkPage = link.getAttribute('href');
            
            // Сравниваем имена файлов
            if (linkPage === currentPage) {
                // Если совпадает - добавляем класс .active
                link.classList.add('active');
            } else {
                // Если не совпадает - убираем класс .active
                link.classList.remove('active');
            }
        });
    }
    
    // ============================================
    // 3. ИНИЦИАЛИЗАЦИЯ (ЗАПУСК ВСЕГО)
    // ============================================
    
    // Функция инициализации темы
    function initTheme() {
        // Получаем сохраненную тему
        const savedTheme = getSavedTheme();
        // Применяем её
        applyTheme(savedTheme);
    }
    
    // Функция инициализации навигации
    function initNavigation() {
        // Подсвечиваем активную страницу
        highlightActivePage();
    }
    
    // ============================================
    // 4. НАСТРАИВАЕМ СОБЫТИЯ (ЧТО ПРОИСХОДИТ ПРИ КЛИКАХ)
    // ============================================
    
    // Если кнопка темы найдена на странице
    if (themeToggle) {
        // Добавляем обработчик клика на кнопку
        // ВАЖНО: toggleTheme без скобок - передаем ФУНКЦИЮ, а не результат её вызова
        themeToggle.addEventListener('click', toggleTheme);
    }
    
    // ============================================
    // 5. ЗАПУСКАЕМ ВСЁ ПРИ ЗАГРУЗКЕ СТРАНИЦЫ
    // ============================================
    
    // Запускаем инициализацию темы
    initTheme();
    
    // Запускаем инициализацию навигации
    initNavigation();
    
    // Сообщение в консоль для отладки (можно убрать)
    console.log('Страница загружена! Тема:', getSavedTheme());
    
});
```

### Разбор сложных моментов:

1. **`DOMContentLoaded`**: Ждем загрузки HTML, иначе скрипт не найдет элементы
2. **`localStorage`**: Сохраняет данные в браузере пользователя
3. **`classList`**: Управление классами CSS через JavaScript
4. **`addEventListener`**: "Слушаем" события (клики, нажатия клавиш)
5. **`forEach`**: Перебираем все найденные элементы

---

## 🔗 Шаг 4: Создаем страницу "О проекте" (about.html)

### Что делаем:
Создаем вторую страницу с такой же навигацией, но другим контентом.

### Код с комментариями:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <!-- ВСЁ ТОЧНО ТАК ЖЕ КАК В index.html -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebDev School - О проекте</title> <!-- Меняем только заголовок -->
    
    <!-- Те же самые подключения -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="style.css"> <!-- Один и тот же CSS файл! -->
</head>
<body>
    <!-- НАВИГАЦИЯ ТАКАЯ ЖЕ, НО... -->
    <nav class="navbar">
        <div class="nav-container">
            <a href="index.html" class="logo">
                <i class="fas fa-code"></i> WebDev School
            </a>
            
            <ul class="nav-menu">
                <!-- ОБРАТИТЕ ВНИМАНИЕ: класс active теперь на ссылке "О проекте" -->
                <li><a href="index.html" class="nav-link"> <!-- Без active -->
                    <i class="fas fa-home"></i> Главная
                </a></li>
                <li><a href="about.html" class="nav-link active"> <!-- С active -->
                    <i class="fas fa-info-circle"></i> О проекте
                </a></li>
                <li><a href="gallery.html" class="nav-link"> <!-- Без active -->
                    <i class="fas fa-images"></i> Галерея
                </a></li>
            </ul>
            
            <!-- ТА ЖЕ КНОПКА ТЕМЫ -->
            <button id="theme-toggle" class="theme-btn">
                <i class="fas fa-moon"></i> Тёмная тема
            </button>
        </div>
    </nav>
    
    <!-- ДРУГОЙ КОНТЕНТ -->
    <main class="main-content">
        <div class="container">
            <!-- Заголовок страницы -->
            <h1>О нашем проекте</h1>
            
            <!-- Секции с информацией -->
            <div class="about-section">
                <h2><i class="fas fa-rocket"></i> Наша миссия</h2>
                <p>Мы учим веб-разработке с нуля!</p>
            </div>
            
            <div class="about-section">
                <h2><i class="fas fa-users"></i> Для кого этот курс</h2>
                <p>Для всех, кто хочет создавать сайты.</p>
            </div>
        </div>
    </main>
    
    <!-- ТАКОЙ ЖЕ ПОДВАЛ -->
    <footer class="footer">
        <div class="footer-content">
            <p>© 2023 WebDev School</p>
        </div>
    </footer>
    
    <!-- ТОТ ЖЕ СКРИПТ -->
    <script src="script.js"></script>
</body>
</html>
```

### Важные моменты:

1. **Навигация одинаковая**: Копируем из index.html
2. **Активная ссылка меняется**: Класс `active` на текущей странице
3. **Контент разный**: Меняем только содержимое внутри `<main>`
4. **Подключения те же**: CSS и JS файлы те же самые

**ВНИМАНИЕ:** В реальном коде JavaScript сам определит активную страницу. Класс `active` в HTML можно не ставить - скрипт добавит его автоматически!

---

## 🖼️ Шаг 5: Создаем страницу "Галерея" (gallery.html)

### Что делаем:
Создаем третью страницу с галереей проектов.

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebDev School - Галерея</title>
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <nav class="navbar">
        <div class="nav-container">
            <a href="index.html" class="logo">
                <i class="fas fa-code"></i> WebDev School
            </a>
            
            <ul class="nav-menu">
                <li><a href="index.html" class="nav-link">
                    <i class="fas fa-home"></i> Главная
                </a></li>
                <li><a href="about.html" class="nav-link">
                    <i class="fas fa-info-circle"></i> О проекте
                </a></li>
                <li><a href="gallery.html" class="nav-link active">
                    <i class="fas fa-images"></i> Галерея
                </a></li>
            </ul>
            
            <button id="theme-toggle" class="theme-btn">
                <i class="fas fa-moon"></i> Тёмная тема
            </button>
        </div>
    </nav>
    
    <main class="main-content">
        <div class="container">
            <h1>Галерея проектов</h1>
            
            <!-- Карточки проектов -->
            <div class="gallery">
                <div class="project-card">
                    <img src="https://placehold.co/400x250/4a6fa5/ffffff?text=Проект+1" alt="Проект 1">
                    <h3>Лендинг страница</h3>
                    <p>Красивая одностраничная страница.</p>
                </div>
                
                <div class="project-card">
                    <img src="https://placehold.co/400x250/2c3e50/ffffff?text=Проект+2" alt="Проект 2">
                    <h3>Персональный блог</h3>
                    <p>Сайт для публикации статей.</p>
                </div>
            </div>
        </div>
    </main>
    
    <footer class="footer">
        <div class="footer-content">
            <p>© 2023 WebDev School</p>
        </div>
    </footer>
    
    <script src="script.js"></script>
</body>
</html>
```

### Добавляем стили для галереи в style.css:

```css
/* Добавляем в КОНЕЦ style.css */

/* ============================= */
/* СТИЛИ ДЛЯ ГАЛЕРЕИ */
/* ============================= */

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin: 2rem 0;
}

.project-card {
    background-color: var(--container-bg);
    border: 1px solid var(--border-color);
    border-radius: 10px;
    overflow: hidden; /* Чтобы картинка не выходила за границы */
    transition: transform 0.3s;
}

.project-card:hover {
    transform: translateY(-5px); /* Эффект поднятия при наведении */
}

.project-card img {
    width: 100%; /* Занимает всю ширину карточки */
    height: 200px;
    object-fit: cover; /* Сохраняет пропорции картинки */
}

.project-card h3 {
    padding: 1rem 1rem 0.5rem;
    color: var(--primary-color);
}

.project-card p {
    padding: 0 1rem 1rem;
}

/* ============================= */
/* СТИЛИ ДЛЯ СТРАНИЦЫ "О ПРОЕКТЕ" */
/* ============================= */

.about-section {
    background-color: var(--container-bg);
    border: 1px solid var(--border-color);
    border-radius: 10px;
    padding: 1.5rem;
    margin-bottom: 1.5rem;
}

.about-section h2 {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-top: 0;
}

.about-section h2 i {
    color: var(--primary-color);
}
```

---

## ✅ Шаг 6: Тестирование и отладка

### Что проверяем:

1. **Переключение темы работает?**
   - Открываем index.html
   - Нажимаем "Тёмная тема" → страница темнеет
   - Перезагружаем страницу → тема сохраняется
   - Переходим на about.html → тема та же

2. **Навигация работает?**
   - Нажимаем "О проекте" → переходим на about.html
   - Нажимаем "Галерея" → переходим на gallery.html
   - Нажимаем "Главная" → возвращаемся на index.html

3. **Активная страница подсвечивается?**
   - На about.html ссылка "О проекте" синяя
   - На gallery.html ссылка "Галерея" синяя
   - На index.html ссылка "Главная" синяя

4. **Адаптивность работает?**
   - Уменьшаем окно браузера
   - Проверяем, как выглядит на мобильном

### Что делать, если не работает:

1. **Проверьте пути к файлам:**
   - Все файлы в одной папке?
   - В href правильные имена файлов?

2. **Проверьте консоль браузера:**
   - F12 → Console
   - Есть ли красные ошибки?

3. **Проверьте localStorage:**
   - F12 → Application → Local Storage
   - Видно ли ключ 'theme'?

---

## 💡 Советы и подсказки

### Для учителя:
1. **Объясняйте по частям**: Сначала HTML, потом CSS, потом JS
2. **Показывайте результат после каждого шага**
3. **Используйте DevTools**: Покажите как проверять темы
4. **Задавайте вопросы**: "Что произойдет, если...?"

### Частые ошибки учеников:
1. **Файлы в разных папках** → Ссылки не работают
2. **Опечатки в именах файлов** → 404 ошибка
3. **Забыли подключить скрипт** → JavaScript не работает
4. **Проблемы с кэшем браузера** → Ctrl+F5 для очистки

### Отладка через console.log():
```javascript
// Добавьте в скрипт для отладки
console.log('Кнопка найдена:', themeToggle);
console.log('Текущая тема:', getSavedTheme());
console.log('Текущая страница:', window.location.pathname);
```

---

## 🔧 Дополнительные задания

### Уровень 1 (для всех):
1. **Добавьте четвертую страницу** "Контакты" (contacts.html)
2. **Измените основной цвет темы** с синего на зеленый
3. **Добавьте логотипу анимацию** при наведении

### Уровень 2 (средняя сложность):
1. **Создайте систему цветовых тем** (синяя, зеленая, фиолетовая)
2. **Добавьте плавный переход** между страницами
3. **Создайте мобильное меню** с кнопкой "гамбургер"

### Уровень 3 (продвинутый):
1. **Сохраняйте несколько настроек** (тема, размер шрифта, язык)
2. **Добавьте переключатель языка** (русский/английский)
3. **Создайте систему уведомлений** при смене темы

### Творческое задание:
"Создайте персональный сайт-портфолио с:
- Главная: о себе
- Проекты: галерея работ
- Контакты: форма обратной связи
- Темная тема с вашим фирменным цветом"

---

