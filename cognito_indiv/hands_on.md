# Hands-on: регистрация и вход пользователей с Amazon Cognito

## Цель

Создать пул пользователей Amazon Cognito, подключить к нему веб-приложение на `localhost:3000`, зарегистрировать пользователя с подтверждением email, выполнить вход и проверить, что происходит при неверном пароле. В конце удалить ресурсы.

Время: около 30 минут. Стоимость: $0 (в пуле 1 пользователь, это внутри бесплатных 10 000 MAU).

## Что нужно перед началом

- Аккаунт AWS и IAM-пользователь/роль с доступом к Amazon Cognito (например, политика `AmazonCognitoPowerUser`). Ключи доступа создавать не нужно: работа идёт через консоль.
- Включённый бюджет ZeroSpend (ЛР2).
- Регион **Europe (Frankfurt) `eu-central-1`**.
- Настоящий email, на который придёт код подтверждения.
- Приложение, которое запускается на `http://localhost:3000` и имеет маршрут `/login`. Подойдёт любой пример из «Quick setup guide» в консоли (Go, Java, Node.js, Python).
- Все ресурсы называем с префиксом `ind-` и тегом `Lab = individual`.

## Шаги

### 1. Проверьте исходное состояние

1. Откройте консоль AWS → **Amazon Cognito** → **User pools**.
2. Убедитесь, что регион Frankfurt и список пуст: `User pools (0)`.

### 2. Создайте приложение и пул

1. Нажмите **Create user pool**.
2. Тип приложения: **Traditional web application**. Имя приложения: `ind-cognito-demo`.
3. Параметры входа (sign-in identifiers): **Email**. Самостоятельная регистрация: включена.
4. Return URL (callback): `http://localhost:3000/callback` (при необходимости замените на маршрут вашего приложения).
5. Добавьте тег `Lab = individual` и нажмите **Create**.
6. Консоль сообщит: `Your application "ind-cognito-demo" and user pool … have been created successfully`.

### 3. Проверьте страницу управляемого входа

1. На экране «Set up resources for your application» нажмите **View login page**.
2. Откроется страница на домене вида `…auth.eu-central-1.amazoncognito.com/login?client_id=…&response_type=code&scope=…` с полем **Email address**.

### 4. Зарегистрируйте пользователя

1. На странице входа нажмите **Create an account**, введите email и пароль.
2. На почту придёт код. Введите его на экране **Confirm your account** и нажмите **Confirm account**.

### 5. Выполните вход из приложения

1. Запустите приложение и откройте `http://localhost:3000/login`.
2. Приложение перенаправит вас на Managed login. Войдите созданным пользователем.
3. При повторном входе Cognito предложит **Sign in as <ваш email>**, потому что сессия на домене Cognito ещё действует.
4. Секрет клиента (если он есть) храните только в переменных окружения, не в репозитории.

### 6. Проверка «что будет, если»: неверный пароль

1. Выйдите или откройте страницу входа в приватном окне.
2. Введите email созданного пользователя и **неправильный** пароль.
3. Ожидаемый результат: ошибка `Invalid input: Incorrect username or password.`, токены не выданы. Сообщение общее и не раскрывает, что именно неверно.

## Проверка результата

- Cognito → ваш пул → **Overview**: заполнены User pool ID, ARN, OpenID Connect configuration URL и Token signing key URL; Feature plan: **Essentials**; Estimated number of users: **1**.
- **Users**: один пользователь, `Email verified = Yes`, `Confirmation status = Confirmed`.
- Шаг 6 привёл к ошибке, а не к входу.

## Удаление ресурсов

1. Cognito → **User pools** → выберите пул → **Delete**.
2. Подтвердите удаление, введя имя пула.
3. Убедитесь, что в списке снова `User pools (0)`.
4. Остановите локальное приложение на `localhost:3000`.
5. Через день проверьте Billing → Bills: расходы на Cognito должны быть $0.

## Источники

- Amazon Cognito Developer Guide: <https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html>
- Amazon Cognito pricing: <https://aws.amazon.com/cognito/pricing/>
