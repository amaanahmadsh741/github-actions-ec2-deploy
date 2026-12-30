# github-actions-ec2-deploy
## Architecture
```mermaid
flowchart LR
  A[Commit to main] --> B[GitHub Actions] -->|rsync over SSH| C[EC2 + Nginx] --> D[Visitor]
```
## Screenshots

### Successful pipeline run
![Successful GitHub Actions run](screenshots/pipeline-success.png)

### Before deployment (Version 1)
![Website showing Version 1](screenshots/version-1.png)

### After automatic deployment (Version 2)
![Website showing Version 2](screenshots/version-2.png)
