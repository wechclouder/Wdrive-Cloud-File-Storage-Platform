# Wdrive-Cloud-File-Storage-Platform
Wdrive — это production-ready облачное хранилище файлов, вдохновлённое Google Drive. Проект позволяет безопасно хранить, организовывать и обмениваться файлами через современный веб-интерфейс.
✨ Возможности
🔐 Регистрация и авторизация (JWT + Refresh Token)
👤 Управление профилем пользователя
📁 Создание и управление папками
📤 Загрузка файлов (Drag & Drop)
📥 Скачивание файлов
✏️ Переименование файлов и папок
🗑️ Корзина с восстановлением удалённых файлов
⭐ Добавление файлов в избранное
🔍 Поиск и сортировка файлов
🔗 Общий доступ по ссылке
🔒 Защита ссылок паролем
⏳ Ограничение срока действия ссылок
🖼️ Предпросмотр изображений и PDF
🌙 Современный адаптивный интерфейс с поддержкой тёмной темы
🏗️ Архитектура

Проект построен как монорепозиторий.

apps/
 ├── web/      # Next.js 15 Frontend
 └── api/      # NestJS Backend

packages/
 ├── contracts/
 └── shared/
Backend
NestJS
Prisma ORM
PostgreSQL
Redis
MinIO (S3 Storage)
JWT Authentication
Swagger API
Frontend
Next.js 15 (App Router)
React
TypeScript
Tailwind CSS
Zustand
TanStack Query
React Hook Form
Zod
shadcn/ui
Infrastructure
Docker
Docker Compose
GitHub Actions
ESLint
Prettier
⚙️ Как работает
Пользователь проходит регистрацию или авторизацию.
Frontend отправляет запросы в Backend API.
Backend обрабатывает бизнес-логику и взаимодействует с PostgreSQL.
Метаданные файлов хранятся в PostgreSQL.
Содержимое файлов хранится в MinIO (S3-совместимое хранилище).
Redis используется для кэширования и вспомогательных серверных задач.
Swagger предоставляет документацию и возможность тестирования API.
🛠️ Используемые технологии
Frontend	Backend	Infrastructure
Next.js 15	NestJS	Docker
React	Prisma	Docker Compose
TypeScript	PostgreSQL	MinIO
Tailwind CSS	Redis	GitHub Actions
TanStack Query	JWT	Swagger
Zustand	Passport	ESLint
shadcn/ui	Class Validator	Prettier
🚀 Запуск проекта
git clone <repository-url>
cd wdrive

cp .env.example .env

docker compose up --build

После запуска приложение будет доступно по адресам:

🌐 Frontend: http://localhost:3000
📚 Swagger API: http://localhost:4000/api/docs
📦 MinIO Console: http://localhost:9001
📌 Статус проекта

Проект разработан как демонстрация современного production-подхода к созданию full-stack приложений и может служить основой для дальнейшего развития облачного файлового сервиса.
