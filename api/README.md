# API-контракты

Ответственный за подготовку: Альберт, с ревью Клима и согласованием с Владом и Игорем.

Контракт действующего MVP находится в [openapi.yaml](openapi.yaml). Статусы сверены с backend на базе коммита `fbfe480`. В контракте они обозначены полем `x-implementation-status`.

| Метод и путь | Статус | Назначение |
|---|---|---|
| `GET /health` | Реализован | Проверяет, что backend отвечает. Подключение к БД не проверяет. |
| `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/users/me` | Реализованы | Регистрация, сессия и текущий пользователь. |
| `GET /api/resume/me`, `PUT /api/resume/me` | Реализованы | Резюме соискателя. |
| `GET /api/company/me`, `PUT /api/company/me` | Реализованы | Компания работодателя. |
| `GET /api/vacancies` | Реализован | Каталог опубликованных вакансий из PostgreSQL; `q`, `city`, `workFormat`, `page`, `pageSize`. |
| `GET /api/vacancies/{vacancyId}` | Реализован | Карточка опубликованной вакансии. |
| `GET /api/employer/vacancies`, `POST /api/employer/vacancies`, `PUT /api/vacancies/{vacancyId}`, `POST /api/employer/vacancies/{vacancyId}/publish`, `POST /api/employer/vacancies/{vacancyId}/close` | Реализованы | Кабинет работодателя, черновик, публикация и закрытие вакансии. |
| `POST /api/vacancies/{vacancyId}/applications`, `GET /api/vacancies/{vacancyId}/applications`, `GET /api/applications/me`, `POST /api/applications/{applicationId}/withdraw`, `PATCH /api/employer/applications/{applicationId}/status` | Реализованы | Отправка, просмотр и обработка откликов. |
| `GET /api/credits/me` | Реализован | Остаток бесплатных откликов. |

Для `GET /api/vacancies` поддерживаются поиск по части названия, точный фильтр по городу, формат работы и пагинация. Фильтры по зарплате, компании, навыкам, полнотекстовый поиск и произвольная сортировка относятся к будущим расширениям.

API откликов возвращает `vacancyTitle` для кабинета кандидата и снимок резюме в camelCase для обеих поддерживаемых версий хранения. Повтор с тем же ключом и идентификатором вакансии возвращает исходный отклик. Пять бесплатных откликов в день — реализованное правило MVP. Результаты исследования приемлемости лимита приведены отдельно в [отчёте по опросу](../research/candidate-survey-results.md).

Изменения публичного контракта согласуются с Климом. Маршрут `/openapi/v1.json` в Development показывает метаданные ASP.NET Core. Ручной контракт дополняет их описанием бизнес-ошибок и типом снимка резюме.
