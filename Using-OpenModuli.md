## Add an Admin User
OpenModuli supports admin user creation via Flask CLI.

1. Activate your virtual environment.
2. Initialize the database tables (if needed):

```bash
flask --app main init-db
```

3. Create an admin user:

```bash
flask --app main create-admin <username>
```

The command prompts for the password securely.
