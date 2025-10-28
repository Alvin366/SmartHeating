# GitHub Setup Guide - Option 1: Web Interface

This guide walks you through creating and setting up the GitHub repository using GitHub's web interface (no command line required).

## Prerequisites

- A GitHub account (free at https://github.com)
- Access to the files in `/config/ClaudeProjects/Office_Heating/`

## Step 1: Create a New Repository on GitHub

1. Go to https://github.com/new
2. Fill in the repository details:
   - **Repository name**: `office-heating-automation`
   - **Description**: `A comprehensive, intelligent heating automation system for office environments using Home Assistant`
   - **Visibility**: Choose `Public` or `Private` based on your preference
   - **Initialize with**: Leave unchecked (we'll upload files instead)
   - Click **Create repository**

3. You'll be taken to your new empty repository page

## Step 2: Upload Repository Files

On your new repository page, you'll see an "Upload files" button or a section that says "Quick setup — if you've done this kind of thing before".

### Method A: Upload Files Directly (Simple)

1. Click the **"Add file"** button (dropdown menu)
2. Select **"Upload files"**
3. Drag and drop files or click to browse

**Files to upload in this order:**

#### Root Level Files
- `.gitignore`
- `README.md`
- `CHANGELOG.md`
- `LICENSE`
- `VERSION`

#### Docs Directory
Create a `docs` folder in the web interface first, then upload:
- `docs/OFFICE_HEATING_AUTOMATION_PLAN.md`
- `docs/OFFICE_HEATING_PLAN_ENHANCEMENTS.md`
- `docs/OFFICE_HEATING_QUICK_REFERENCE.md`
- `docs/OFFICE_HEATING_ARCHITECTURE.md`
- `docs/OFFICE_HEATING_TEST_PLAN.md`
- `docs/OFFICE_HEATING_TEST_EXECUTION_CHECKLIST.md`
- `docs/OFFICE_HEATING_TEST_PLAN_SUMMARY.md`
- `docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md`
- `docs/OFFICE_HEATING_DATA_TESTING_TEST_CASE.md`
- `docs/DATA_STORAGE_AND_ANALYTICS_SUMMARY.md`
- `docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md`

#### Automations Directory
Create an `automations` folder, then upload:
- `automations/heating_activation.yaml`
- `automations/door_management.yaml`
- `automations/temperature_control.yaml`
- `automations/calendar_integration.yaml`
- `automations/weather_compensation.yaml`
- `automations/notification_dispatcher.yaml`
- `automations/event_logger.yaml`
- `automations/away_mode.yaml`

#### Other Directories
Create these folders and upload the README files:
- `dashboard/README.md`
- `config/README.md`
- `scripts/README.md`
- `tests/README.md`
- `templates/README.md`

#### GitHub Workflows
Create `.github/workflows` folder and upload:
- `.github/workflows/test.yml`
- `.github/workflows/lint.yml`
- `.github/workflows/docs-build.yml`
- `.github/workflows/deploy.yml`

### Method B: Upload as ZIP (Faster)

1. On your local system, create a ZIP file of the entire `Office_Heating` directory
2. On GitHub, click **"Add file"** → **"Upload files"**
3. Upload the ZIP file
4. GitHub will automatically extract it

## Step 3: Configure Repository Settings

After uploading files, configure the repository:

### 3a. General Settings
1. Go to **Settings** tab
2. Under **General**:
   - Set default branch to `main` (if not already)
   - Enable **Issues** (for tracking bugs and features)
   - Enable **Discussions** (optional, for community)

### 3b. Branch Protection (Optional but Recommended)

1. Go to **Settings** → **Branches**
2. Click **"Add rule"** under "Branch protection rules"
3. Configure for `main` branch:
   - Pattern name: `main`
   - ✓ Require a pull request before merging
   - ✓ Require status checks to pass before merging
   - ✓ Dismiss stale pull request approvals when new commits are pushed
   - ✓ Restrict who can push to matching branches
   - Click **Create**

### 3c. Enable GitHub Pages (Optional, for Documentation)

1. Go to **Settings** → **Pages**
2. Under "Source", select branch `main` and folder `docs`
3. This will make documentation accessible at: `https://yourusername.github.io/office-heating-automation`

### 3d. Configure Actions (Optional)

1. Go to **Actions** tab
2. GitHub will auto-detect your workflow files
3. Workflows will run on next push/PR
4. Note: Workflows may need adjustments for your specific setup

## Step 4: Create Additional Branches

Create branches for development:

1. Go to the **Code** tab
2. Click the branch selector (shows "main")
3. Type `develop` in the new branch name field
4. Click **"Create branch: develop from main"**

Repeat for feature branches as needed:
- `feature/heating-activation`
- `feature/door-management`
- `feature/calendar-integration`

## Step 5: Create Issue Templates (Optional)

1. Go to **Settings** → **Developer settings** → **Issue and pull request templates** (or look for "Templates" option)
2. Create templates for:
   - Bug report
   - Feature request
   - Test report

Example issue template content:

**Bug Report:**
```markdown
## Description
Brief description of the bug

## Expected Behavior
What should happen?

## Actual Behavior
What actually happened?

## Steps to Reproduce
1. Step one
2. Step two

## Test Case Reference
Related test case (e.g., TC-HEAT-001)

## Environment
- Home Assistant version:
- Zigbee2MQTT version:
```

## Step 6: Create GitHub Project (Optional)

For sprint tracking:

1. Go to **Projects** tab
2. Click **"Create a project"**
3. Name: "Office Heating Development"
4. Template: "Table" or "Board" (Kanban style)
5. Create columns: "To Do", "In Progress", "In Review", "Testing", "Done"

## Step 7: Create Milestones (Optional)

For sprint planning:

1. Go to **Issues** tab
2. Click **"Milestones"** button
3. Create milestone for each sprint:
   - Sprint 1: Core Heating Logic (Week 1)
   - Sprint 2: Door & Temperature (Week 2)
   - Sprint 3: Calendar & Weather (Week 3)
   - Sprint 4: Notifications & Logging (Week 4)
   - Sprint 5: Dashboard & Analytics (Week 5)
   - Sprint 6: Testing & Deployment (Week 6)

## Step 8: Create Initial Issues

Create issues for Sprint 1 work:

1. Go to **Issues** tab
2. Click **"New issue"**
3. Create issues for:
   - Heating activation automation (TC-HEAT-001 to TC-HEAT-005)
   - Temperature monitoring
   - Presence detection
   - Initial dashboard view

Example issue:
```
Title: Implement heating activation automation (TC-HEAT-001 to TC-HEAT-005)
Description:
Implement the core heating activation logic based on presence detection
and temperature thresholds.

Reference: docs/OFFICE_HEATING_AUTOMATION_PLAN.md (lines 200-400)

Acceptance Criteria:
- [ ] Presence detection trigger implemented
- [ ] Temperature threshold validation working
- [ ] Outdoor temperature comparison implemented
- [ ] All TC-HEAT-* test cases passing

Assignee: [Your name]
Milestone: Sprint 1: Core Heating Logic
Labels: sprint-1, heating-activation, test-required
```

## Step 9: Enable GitHub Actions (if needed)

1. Go to **Actions** tab
2. Workflows are auto-detected from `.github/workflows/` files
3. First push will trigger workflows
4. Check workflow runs to verify they work correctly

## Step 10: Make Your First Code Commit

Once repository is set up:

1. Click **"Code"** tab
2. Click the green **"<> Code"** button
3. Copy the HTTPS URL (or SSH if configured)
4. On your local machine:
   ```bash
   cd /path/to/Office_Heating
   git init
   git add .
   git commit -m "Initial commit: Office Heating Automation planning and structure"
   git remote add origin https://github.com/yourusername/office-heating-automation.git
   git branch -M main
   git push -u origin main
   ```

**Note**: If you uploaded files via web interface, you may need to pull first:
```bash
git pull origin main
```

## Step 11: Create README in Repository Root (if needed)

If the README.md wasn't displayed:
1. Go to your repository page
2. Click **"Add file"** → **"Create new file"**
3. Name: `README.md`
4. Paste content from `/config/ClaudeProjects/Office_Heating/README.md`
5. Commit the file

## Repository Structure After Setup

Your GitHub repository should have:

```
office-heating-automation/
├── .github/
│   └── workflows/
│       ├── test.yml
│       ├── lint.yml
│       ├── docs-build.yml
│       └── deploy.yml
├── docs/
│   ├── OFFICE_HEATING_AUTOMATION_PLAN.md
│   ├── OFFICE_HEATING_ARCHITECTURE.md
│   ├── OFFICE_HEATING_TEST_PLAN.md
│   ├── OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md
│   └── ... (8 more docs)
├── automations/
│   ├── heating_activation.yaml
│   ├── door_management.yaml
│   ├── temperature_control.yaml
│   ├── calendar_integration.yaml
│   ├── weather_compensation.yaml
│   ├── notification_dispatcher.yaml
│   ├── event_logger.yaml
│   └── away_mode.yaml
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
└── GITHUB_SETUP_GUIDE.md (this file)
```

## Verification Checklist

After setup, verify:

- [ ] Repository created at `https://github.com/yourusername/office-heating-automation`
- [ ] All documentation files visible in `docs/` folder
- [ ] All automation files visible in `automations/` folder
- [ ] README.md displays correctly on repository home page
- [ ] GitHub Actions workflows show in **Actions** tab
- [ ] Branches created: `main` and `develop`
- [ ] Branch protection rules configured for `main`
- [ ] Issues tab accessible
- [ ] Project board created (optional)
- [ ] Milestones created for 6 sprints (optional)

## Next Steps: Begin Sprint 1

Once repository is set up:

1. Clone the repository to your development machine:
   ```bash
   git clone https://github.com/yourusername/office-heating-automation.git
   cd office-heating-automation
   ```

2. Create feature branch for Sprint 1:
   ```bash
   git checkout -b feature/heating-activation
   ```

3. Reference: [GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md) for Sprint 1 details

4. Start implementing:
   - Presence detection automation
   - Temperature monitoring
   - Heating activation logic
   - Initial testing (TC-HEAT-001 to TC-HEAT-005)

## Troubleshooting

**Q: Files not uploading**
- A: Try uploading in smaller batches
- Create directories first, then upload files into them
- Maximum file size is 25MB per file

**Q: Workflows not running**
- A: Workflows only trigger on push/PR to configured branches
- First workflow run may take a few minutes
- Check **Actions** tab for workflow status

**Q: Can't merge to main**
- A: If branch protection enabled, you need:
  - PR approval (if configured)
  - Status checks to pass (if configured)
  - Create a PR instead of direct push

**Q: Documentation not visible**
- A: Check **Settings** → **Pages** to enable GitHub Pages
- Build may take a few minutes after first push

## Support & Documentation

- GitHub Docs: https://docs.github.com
- This repository: https://github.com/yourusername/office-heating-automation
- Local documentation: `/config/ClaudeProjects/Office_Heating/docs/`

---

**Documentation Location**: `/config/ClaudeProjects/Office_Heating/docs/`

For detailed development workflow, see: [GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md)
