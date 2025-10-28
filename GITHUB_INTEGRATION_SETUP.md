# GitHub Integration Setup - Home Assistant Integration

Since the GitHub integration is already installed on Home Assistant and the repository `Alvin366/SmartHeating` has been created on GitHub, follow these steps to connect everything.

## 🔗 Connecting Local Repository to GitHub

### Prerequisites
- GitHub repository created: `https://github.com/Alvin366/SmartHeating`
- Local files in: `/config/ClaudeProjects/Office_Heating/`
- Git needs to be available on your system

### Option 1: Push Using Git (Recommended for Local Machine)

If you have git installed on your local development machine:

```bash
# Navigate to the local repository
cd /config/ClaudeProjects/Office_Heating

# Initialize git if not already done
git init

# Add all files
git add .

# Make initial commit
git commit -m "Initial commit: Office Heating Automation planning and structure

- Complete system specification (16,500+ lines)
- 11 comprehensive documentation files
- 8 automation file placeholders
- 4 CI/CD workflow configurations
- Test specifications with 48+ test cases
- Ready for Sprint 1 implementation"

# Add remote (replace with your actual repository URL)
git remote add origin https://github.com/Alvin366/SmartHeating.git

# Set main branch
git branch -M main

# Push to GitHub
git push -u origin main
```

### Option 2: Manual File Upload to GitHub

If git is not available, upload files manually:

1. Go to: `https://github.com/Alvin366/SmartHeating`
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop files from `/config/ClaudeProjects/Office_Heating/` into GitHub
4. Commit with message: "Initial commit: Office Heating Automation planning"

---

## 🏠 Configuring Home Assistant GitHub Integration

### Step 1: Get GitHub Personal Access Token

1. Go to: https://github.com/settings/tokens
2. Click **"Generate new token"** → **"Generate new token (classic)"**
3. Configure:
   - Token name: `home-assistant-office-heating`
   - Expiration: 90 days (or longer)
   - Scopes: Select **`repo`** (full control of private repositories)
4. Copy the generated token (you'll only see it once!)

### Step 2: Configure Home Assistant Integration

1. In Home Assistant, go to: **Settings** → **Devices & Services**
2. Click **"Create Automation"** or go to **"Automations"**
3. Create a new automation to monitor GitHub repository:

```yaml
alias: "GitHub - SmartHeating Repository Monitor"
description: "Monitor Alvin366/SmartHeating repository for changes"
trigger:
  - platform: webhook
    webhook_id: github_smartheating_webhook
    allowed_methods:
      - POST
condition: []
action:
  - service: persistent_notification.create
    data:
      title: "GitHub Update - SmartHeating"
      message: "Repository {{ trigger.json.action }}: {{ trigger.json.repository.full_name }}"
mode: single
```

### Step 3: Setup Webhook (Optional but Recommended)

To receive real-time GitHub notifications in Home Assistant:

1. Go to: `https://github.com/Alvin366/SmartHeating/settings/hooks`
2. Click **"Add webhook"**
3. Configure:
   - **Payload URL**: `https://your-home-assistant-url/api/webhook/github_smartheating_webhook`
   - **Content type**: `application/json`
   - **Events**: Select **"Push events"** and **"Pull requests"**
   - **Active**: ✓ Checked
4. Click **"Add webhook"**

---

## 📋 File Upload Checklist

Ensure these files/folders are in your GitHub repository:

### Documentation (11 files in `/docs/`)
- [ ] OFFICE_HEATING_AUTOMATION_PLAN.md
- [ ] OFFICE_HEATING_ARCHITECTURE.md
- [ ] OFFICE_HEATING_PLAN_ENHANCEMENTS.md
- [ ] OFFICE_HEATING_TEST_PLAN.md
- [ ] OFFICE_HEATING_TEST_EXECUTION_CHECKLIST.md
- [ ] OFFICE_HEATING_TEST_PLAN_SUMMARY.md
- [ ] OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md
- [ ] OFFICE_HEATING_DATA_TESTING_TEST_CASE.md
- [ ] DATA_STORAGE_AND_ANALYTICS_SUMMARY.md
- [ ] OFFICE_HEATING_QUICK_REFERENCE.md
- [ ] GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md

### Configuration Files (Root Level)
- [ ] README.md
- [ ] CHANGELOG.md
- [ ] LICENSE
- [ ] VERSION
- [ ] .gitignore
- [ ] QUICK_START.md
- [ ] GITHUB_SETUP_GUIDE.md
- [ ] REPOSITORY_SUMMARY.md
- [ ] INDEX.md
- [ ] DEPLOYMENT_READY.txt
- [ ] GITHUB_INTEGRATION_SETUP.md (this file)

### Automations (8 files in `/automations/`)
- [ ] heating_activation.yaml
- [ ] door_management.yaml
- [ ] temperature_control.yaml
- [ ] calendar_integration.yaml
- [ ] weather_compensation.yaml
- [ ] notification_dispatcher.yaml
- [ ] event_logger.yaml
- [ ] away_mode.yaml

### Workflows (4 files in `/.github/workflows/`)
- [ ] test.yml
- [ ] lint.yml
- [ ] docs-build.yml
- [ ] deploy.yml

### Placeholder Directories
- [ ] dashboard/README.md
- [ ] config/README.md
- [ ] scripts/README.md
- [ ] tests/README.md
- [ ] templates/README.md

---

## 🔄 Syncing Local to GitHub

Once files are in GitHub, keep them in sync:

### Pull Latest Changes
```bash
cd /config/ClaudeProjects/Office_Heating
git pull origin main
```

### Push Local Changes
```bash
cd /config/ClaudeProjects/Office_Heating
git add .
git commit -m "Description of changes"
git push origin main
```

### Create Feature Branch for Sprint 1
```bash
git checkout -b feature/heating-activation
# Make your changes
git add .
git commit -m "Sprint 1: Implement heating activation logic"
git push -u origin feature/heating-activation
```

Then create a Pull Request on GitHub to merge to `main`.

---

## 📊 Repository Structure on GitHub

Your GitHub repository should now have:

```
Alvin366/SmartHeating/
├── .github/
│   └── workflows/
│       ├── test.yml
│       ├── lint.yml
│       ├── docs-build.yml
│       └── deploy.yml
├── docs/
│   ├── OFFICE_HEATING_AUTOMATION_PLAN.md
│   ├── OFFICE_HEATING_ARCHITECTURE.md
│   ├── ... (11 documentation files)
├── automations/
│   ├── heating_activation.yaml
│   ├── door_management.yaml
│   ├── ... (8 automation files)
├── dashboard/
│   └── README.md
├── config/
│   └── README.md
├── scripts/
│   └── README.md
├── tests/
│   └── README.md
├── templates/
│   └── README.md
├── .gitignore
├── README.md
├── CHANGELOG.md
├── LICENSE
├── VERSION
├── QUICK_START.md
├── GITHUB_SETUP_GUIDE.md
├── REPOSITORY_SUMMARY.md
├── INDEX.md
└── GITHUB_INTEGRATION_SETUP.md
```

---

## 🚀 Next: Begin Sprint 1

Once repository is synced to GitHub:

1. **Clone the repository**
   ```bash
   git clone https://github.com/Alvin366/SmartHeating.git
   cd SmartHeating
   ```

2. **Create feature branch**
   ```bash
   git checkout -b feature/heating-activation
   ```

3. **Start implementation**
   - Review: `docs/OFFICE_HEATING_AUTOMATION_PLAN.md`
   - Implement: `automations/heating_activation.yaml`
   - Test: TC-HEAT-001 to TC-HEAT-005

4. **Create Pull Request**
   - Push changes
   - Create PR to `main` branch
   - Request review
   - Merge after approval

5. **Release v1.0.0**
   - Create tag: `git tag -a v1.0.0 -m "Sprint 1 Release"`
   - Push tag: `git push origin v1.0.0`
   - Create GitHub Release

---

## 🔐 Security Notes

**GitHub Personal Access Token**
- Keep token secure - never commit it to repository
- Store in Home Assistant secrets if needed
- Rotate tokens periodically (90 days recommended)

**Repository Settings**
1. Go to: `https://github.com/Alvin366/SmartHeating/settings`
2. Configure:
   - Branch protection on `main` (recommended)
   - Require pull request reviews before merge
   - Require status checks to pass
   - Dismiss stale pull request approvals

---

## ✅ Verification Checklist

- [ ] GitHub repository `Alvin366/SmartHeating` exists
- [ ] All files uploaded to GitHub
- [ ] `.gitignore` is in place
- [ ] README.md displays correctly
- [ ] GitHub Actions workflows visible in Actions tab
- [ ] Branches created: `main` and `develop`
- [ ] GitHub integration installed on Home Assistant
- [ ] Personal access token created (stored safely)
- [ ] Webhook configured (optional)
- [ ] Ready to clone and begin Sprint 1

---

## 📞 Troubleshooting

### Files not appearing on GitHub
- Check that `git push` completed successfully
- Verify files weren't in `.gitignore`
- Refresh GitHub page (Ctrl+Shift+R)

### Workflows not running
- Check that workflow files are in `.github/workflows/`
- Verify YAML syntax is correct
- Workflows only trigger on push to configured branches

### Can't push to repository
- Verify git credentials are set up
- Check that you have push access
- For HTTPS, may need to use Personal Access Token as password

### Home Assistant integration not showing updates
- Verify webhook URL is accessible from GitHub
- Check Home Assistant logs for webhook errors
- Confirm GitHub webhook is active in repository settings

---

## 🎯 Development Workflow Going Forward

### For Each Sprint

1. **Create feature branch**
   ```bash
   git checkout -b feature/[feature-name]
   ```

2. **Implement and test**
   - Follow test plan specifications
   - Keep commits clean and descriptive
   - Push regularly to GitHub

3. **Create Pull Request**
   - Describe changes clearly
   - Reference related test cases
   - Request code review

4. **Merge to main**
   - After review approval
   - All tests passing
   - Create release tag

5. **Deploy**
   - Push to main triggers deployment workflow
   - Monitor GitHub Actions for completion
   - Verify in Home Assistant

---

## 📚 Reference Documents

- **Local Path**: `/config/ClaudeProjects/Office_Heating/`
- **GitHub URL**: `https://github.com/Alvin366/SmartHeating`
- **Development Guide**: `docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md`
- **Quick Reference**: `docs/OFFICE_HEATING_QUICK_REFERENCE.md`
- **Sprint 1 Plan**: `docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md` (Sprint 1 section)

---

**Last Updated**: 2025-10-28
**Project**: Office Heating Automation
**Repository**: Alvin366/SmartHeating
**Status**: Ready for Sprint 1 Implementation
