# github-actions-ec2-deploy
## Architecture
```mermaid
flowchart LR
  A[Commit to main] --> B[GitHub Actions] -->|rsync over SSH| C[EC2 + Nginx] --> D[Visitor]
```
