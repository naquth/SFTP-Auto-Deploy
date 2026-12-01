# GitHub Actions — SFTP Auto Deploy

Automatically upload repository files to an SFTP server whenever code is pushed to the `main` branch.

## 1. Configure GitHub Secrets

In your GitHub repository, open **Settings → Secrets and variables → Actions** and add:

- `SFTP_USER` — SFTP username
- `SFTP_HOST` — SFTP hostname or IP address
- `SFTP_PORT` — SFTP port (for example, `2022`)
- `SFTP_PASS` — SFTP password

## 2. Add the workflow

Place the `.github` folder from this project in the root of your GitHub repository.

The workflow file must be located at:

`.github/workflows/deploy.yml`

## 3. Deploy

Push a commit to the `main` branch. GitHub Actions will check out the repository and upload files to the SFTP destination.

## Notes

- `remote_path: '/'` is retained from the supplied configuration. Confirm that `/` is the intended destination directory for your SFTP account.
- This workflow uploads files only; it does not restart the application.
- `local_path: './*'` is retained as requested.
