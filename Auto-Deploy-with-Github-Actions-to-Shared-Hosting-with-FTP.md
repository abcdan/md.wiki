# FTP Deploy GitHub Action 🚀

Automate your deployments to shared hosting with ease using GitHub Actions and FTP! This workflow ensures that every push to your `main` branch gets seamlessly deployed to your shared hosting server. No more manual uploads—let automation do the heavy lifting for you. 😎

## What's this?

**FTP Deploy** is a GitHub Actions workflow designed to automatically deploy your website or application to a shared hosting environment via FTP whenever you push changes to your repository. It's perfect for projects hosted on platforms that support FTP access, allowing you to maintain a smooth and efficient deployment process without the need for complex CI/CD pipelines.

## How does it work?

1. **Trigger**: The workflow is triggered every time you push changes to the `main` branch (you can customize this branch as needed).
2. **Checkout**: It checks out your repository's latest code.
3. **Deploy**: Using the `SamKirkland/FTP-Deploy-Action`, it uploads your files to your shared hosting server via FTP or FTPS.

## Setup Guide 🛠️

### 1. Prerequisites

Before setting up the GitHub Action, make sure you have the following:

- **FTP Credentials**: You'll need your FTP host, username, password, port (usually `21`), and the destination directory on your server.
- **GitHub Repository**: Your project should be hosted on GitHub.
- **GitHub Secrets**: To keep your FTP credentials secure, you'll store them as GitHub Secrets.

### 2. Store FTP Credentials as GitHub Secrets 🔒

1. **Navigate to Your Repository** on GitHub.
2. **Go to Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
3. **Add the Following Secrets**:
   - `FTP_HOST`: Your FTP server hostname (e.g., `ftp.example.com`)
   - `FTP_USERNAME`: Your FTP username
   - `FTP_PASSWORD`: Your FTP password
   - `FTP_PORT`: (Optional) FTP port, defaults to `21` if not specified
   - `FTP_DEST_DIR`: (Optional) Destination directory on the server (e.g., `/public_html`)

### 3. Create the GitHub Actions Workflow File 📄

In your repository, create a new file at `.github/workflows/deploy.yml` and paste the following content:

```yaml
name: FTP Deploy

on:
  push:
    branches:
      - main  # Change this to your default branch if different

jobs:
  ftp-deploy:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Checkout the repository
      - name: Checkout Repository
        uses: actions/checkout@v3

      # Step 2: Deploy to FTP Server
      - name: FTP Deploy
        uses: SamKirkland/FTP-Deploy-Action@4.3.0
        with:
          server: ${{ secrets.FTP_HOST }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          port: ${{ secrets.FTP_PORT }}  # Optional, defaults to 21
          local-dir: ./public_html/  # Directory to upload, adjust if needed
          server-dir: ${{ secrets.FTP_DEST_DIR }}  # Optional, specify the destination directory
          protocol: ftps  # or 'ftp' if your server does not support secure FTP
          # If your FTP server requires passive mode, you can enable it:
          # passive: true
          # To ignore certain files, you can use:
          # exclude: |
          #   .git*
          #   node_modules
```

### 4. Customize the Workflow 📋

- **Branch Name**: If your main branch isn't named `main`, update the `branches` section accordingly.
- **Local Directory**: Change `local-dir` if your deployable files are in a different directory (e.g., `./dist/`).
- **Server Directory**: Specify the target directory on your server by setting `FTP_DEST_DIR` in GitHub Secrets.
- **Protocol**: Use `ftps` for secure FTP. If your server only supports plain FTP, change it to `ftp`.
- **Passive Mode**: Uncomment `passive: true` if your FTP server requires passive mode.
- **Exclusions**: Use the `exclude` field to prevent certain files or directories from being uploaded.

### 5. Commit and Push 🔄

Once you've set up the workflow file:

1. **Commit the File**:
   ```bash
   git add .github/workflows/deploy.yml
   git commit -m "Add FTP deployment workflow"
   git push origin main
   ```
2. **GitHub Actions** will automatically trigger the workflow on the next push to the `main` branch.

### 6. Monitor Your Deployment 👀

- **Check Actions**: Go to the **Actions** tab in your GitHub repository to see the status of your deployments.
- **Logs**: Click on the latest run to view detailed logs and ensure everything is working smoothly.

## Advanced Configuration 🌟

### Excluding Files and Directories ❌

To prevent specific files or directories from being uploaded, use the `exclude` option:

```yaml
exclude: |
  .git*
  node_modules
  README.md
```

### Using Passive Mode 🏖️

If your FTP server requires passive mode, enable it by uncommenting the `passive` line:

```yaml
passive: true
```

### Example with Exclusions and Passive Mode

```yaml
- name: FTP Deploy
  uses: SamKirkland/FTP-Deploy-Action@4.3.0
  with:
    server: ${{ secrets.FTP_HOST }}
    username: ${{ secrets.FTP_USERNAME }}
    password: ${{ secrets.FTP_PASSWORD }}
    port: ${{ secrets.FTP_PORT }}
    local-dir: ./public_html/
    server-dir: ${{ secrets.FTP_DEST_DIR }}
    protocol: ftps
    passive: true
    exclude: |
      .git*
      node_modules
      README.md
```

## Tips & Best Practices 💡

- **Secure Your Secrets**: Always store sensitive information like FTP credentials in GitHub Secrets to keep them safe.
- **Test Locally**: Before automating, manually upload your files via FTP to ensure your credentials and directories are correct.
- **Use FTPS When Possible**: FTPS encrypts your data during transfer, adding an extra layer of security.
- **Monitor Deployments**: Regularly check the **Actions** tab to monitor your deployments and quickly address any issues.
- **Keep Your Repository Clean**: Use the `exclude` option to avoid uploading unnecessary files, keeping your server tidy.

## Troubleshooting 🛠️

- **Failed Deployments**:
  - **Check Credentials**: Ensure that your FTP credentials in GitHub Secrets are correct.
  - **Verify Server Details**: Make sure the FTP host, port, and destination directory are accurate.
  - **Passive Mode**: Some servers require passive mode. Try enabling it if you're facing connection issues.
  - **Permissions**: Ensure that the FTP user has the necessary permissions to upload files to the specified directory.

- **Excluded Files Still Uploading**:
  - **Pattern Matching**: Ensure that your exclusion patterns correctly match the files or directories you want to exclude.
  - **Syntax**: Verify that the `exclude` section follows the correct YAML syntax.

- **Connection Timeout or Refused**:
  - **Server Status**: Check if your FTP server is up and running.
  - **Firewall Settings**: Ensure that your server's firewall isn't blocking FTP connections.
  - **Correct Protocol**: Use `ftps` if your server requires secure FTP.

## License 📄

This GitHub Action setup is provided under the [MIT License](https://opensource.org/licenses/MIT). Feel free to use, modify, and distribute it as needed. Just remember to keep your secrets safe! 🔐

## Can I see it in action?

Absolutely! Once set up, every push to your `main` branch will trigger the deployment. Check the **Actions** tab in your repository to watch the workflow run live. If everything is configured correctly, your latest changes will be live on your shared hosting server in no time! 🎉

## What's the current version?

This setup uses `SamKirkland/FTP-Deploy-Action@4.3.0`. Make sure to check the [action's repository](https://github.com/SamKirkland/FTP-Deploy-Action) for updates or newer versions to stay up-to-date with improvements and bug fixes.

---

Happy deploying! If you run into any issues or have suggestions for improvements, feel free to open an issue or contribute to the project. Let's keep automating and making deployments smoother together! 🤝✨