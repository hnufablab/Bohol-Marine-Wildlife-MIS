Follow the steps below to set up and run the project on your local machine.

### 1. Clone the Repository

```bash
copy the folder bmw-mis-code to your device
cd <bmw-mis-code>
```

### 2. Set Up the Environment File

-   Copy the example environment file:
    ```bash
    cp .env.example .env
    ```
-   Open the `.env` file and configure the following:

#### ➤ Database Settings

Update with your local database configuration:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

#### ➤ Mailer Settings

Set up the email that will be used by the system for sending mails:

```
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io         # or smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@example.com
MAIL_PASSWORD=your_email_password_or_app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your_email@example.com
MAIL_FROM_NAME="${APP_NAME}"
```

### 3. Install PHP Dependencies

```bash
composer install
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Migrate the Database

Make sure your database is created before running this command:

```bash
php artisan migrate
```

> (Optional) Run seeders if you want sample data:

```bash
php artisan db:seed
```

### 6. Create Storage Symlink

Create a symbolic link from `public/storage` to `storage/app/public`:

```bash
php artisan storage:link
```

### 7. Install Frontend Dependencies

```bash
npm install
```

### 8. Compile Frontend Assets

```bash
npm run dev
```

### 9. Start the Development Server

```bash
php artisan serve
```

---

✅ **You're all set!** Visit `http://127.0.0.1:8000` in your browser to view the application.
