The library requires some environment variables to be set. You can set them in a `.env` file in the root directory of the repository. The following variables are required:
```bash
PANDA_PATROL_URL=http://localhost:8000 # URL where requests from tests (i.e. create patrol, create patrol group, etc.) are sent to
PANDA_PATROL_ENV=dev # Environment of the Panda Patrol backend and frontend. If "dev", then all logs are always printed. Otherwise logs are not printed unless `store_logs = False`.
PANDA_DATABASE_URL=sqlite:///panda_patrol.db # Database URL of the Panda Patrol backend. Note that you may need to install additional dependencies for your database if you are not using SQLite.

# The following variables are only required if you want to setup alerts. These values are dependent on your email provider.
SMTP_SERVER=localhost # SMTP server to use for sending emails
SMTP_PORT=1025 # SMTP port to use for sending emails
SMTP_USER=panda # SMTP username to use for sending emails
SMTP_PASS=bamboolover # SMTP password to use for sending emails
PATROL_EMAIL=panda@patrol.com # Email address that Panda Patrol will send emails from
```
