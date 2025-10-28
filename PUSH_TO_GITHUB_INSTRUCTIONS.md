# Push to GitHub - Complete Instructions

Since `git` is not available in the Home Assistant environment, use one of these methods to push files to your GitHub repository `Alvin366/SmartHeating`.

---

## Method 1: Home Assistant GitHub Integration (Recommended)

Since GitHub integration is already installed on Home Assistant, use it to sync files.

### Step 1: Configure GitHub Integration in Home Assistant

1. Go to **Settings** → **Devices & Services** → **Integrations**
2. Search for **GitHub** integration
3. Click on the GitHub integration if already installed
4. Click **Configure** to set up repository sync

### Step 2: Create Automation to Sync Files

Create a Home Assistant automation to sync your repository:

```yaml
alias: "GitHub - SmartHeating Repository Sync"
description: "Sync Office_Heating project to GitHub repository"
trigger:
  - platform: time
    at: "23:59:00"  # Daily sync at 11:59 PM
condition: []
action:
  - service: shell_command.github_push
    data:
      repo_path: "/config/ClaudeProjects/Office_Heating"
      commit_message: "Daily sync: Office Heating Automation project"
mode: single
```

Then add this to your `configuration.yaml`:

```yaml
shell_command:
  github_push: |
    cd {{ repo_path }} && \
    git config user.name "Home Assistant" && \
    git config user.email "ha@homeassistant.local" && \
    git add . && \
    git commit -m "{{ commit_message }}" || true && \
    git push origin main
```

---

## Method 2: Manual Upload via GitHub Web Interface (Simplest)

### Step 1: Prepare Files for Upload

All files are ready in: `/config/ClaudeProjects/Office_Heating/`

### Step 2: Go to GitHub Repository

Navigate to: https://github.com/Alvin366/SmartHeating

### Step 3: Upload Files

#### Option A: Individual File Upload

1. Click **"Add file"** → **"Upload files"**
2. Drag and drop files from `/config/ClaudeProjects/Office_Heating/`
3. Commit with message: `"Initial commit: Office Heating Automation planning"`

#### Option B: Upload as ZIP (Faster)

1. **Create ZIP on your local machine**:
   ```bash
   cd /path/to/Office_Heating
   zip -r SmartHeating.zip .
   ```

2. **Go to GitHub**: https://github.com/Alvin366/SmartHeating

3. **Upload ZIP**:
   - Click **"Add file"** → **"Upload files"**
   - Select the ZIP file
   - GitHub will extract it automatically
   - Commit: `"Initial commit: Office Heating Automation planning"`

---

## Method 3: GitHub Desktop (If You Have It)

If you have GitHub Desktop installed on your development machine:

1. **Clone the repository**:
   - Open GitHub Desktop
   - Click **"File"** → **"Clone Repository"**
   - Enter: `Alvin366/SmartHeating`
   - Choose location to clone

2. **Copy files**:
   - Copy all files from `/config/ClaudeProjects/Office_Heating/`
   - Paste into the cloned repository directory

3. **Commit and push**:
   - GitHub Desktop will detect changes
   - Write commit message: `"Initial commit: Office Heating Automation planning"`
   - Click **"Commit to main"**
   - Click **"Push to origin"**

---

## Method 4: VS Code with GitHub Integration

If you use VS Code with GitHub extension:

1. **Open the repository folder**:
   - File → Open Folder
   - Select: `/config/ClaudeProjects/Office_Heating/`

2. **Initialize Git**:
   - Open Terminal
   - Run: `git init`

3. **Commit and Push**:
   - Click Source Control icon (left sidebar)
   - Stage all changes
   - Write commit message
   - Click Commit
   - Click Sync

---

## Method 5: Using curl to Upload (Advanced)

You can use GitHub's API to upload files programmatically:

```bash
#!/bin/bash

# Configuration
GITHUB_TOKEN="your_personal_access_token"
REPO="Alvin366/SmartHeating"
BRANCH="main"
REPO_PATH="/config/ClaudeProjects/Office_Heating"

# Create GitHub personal access token:
# 1. Go to https://github.com/settings/tokens
# 2. Generate new token (classic)
# 3. Select 'repo' scope
# 4. Copy token and use below

# Upload all files
for file in $(find "$REPO_PATH" -type f); do
    relative_path="${file#$REPO_PATH/}"

    # Read file content
    content=$(cat "$file" | base64)

    # Create upload payload
    payload=$(cat <<EOF
    {
      "message": "Initial commit: Office Heating Automation planning",
      "content": "$content",
      "branch": "$BRANCH"
    }
EOF
    )

    # Upload to GitHub
    curl -X PUT \
      -H "Authorization: token $GITHUB_TOKEN" \
      -H "Content-Type: application/json" \
      -d "$payload" \
      "https://api.github.com/repos/$REPO/contents/$relative_path"
done
```

---

## My Recommended Approach

Given your situation, I recommend:

### **Option 1: GitHub Web Interface (Easiest)**
- No setup required
- 10-15 minutes
- Works from any device

**Steps**:
1. Go to https://github.com/Alvin366/SmartHeating
2. Click **"Add file"** → **"Upload files"**
3. Drag all files from `/config/ClaudeProjects/Office_Heating/`
4. Commit with message: `"Initial commit: Office Heating Automation planning"`

### **Option 2: Home Assistant Automation (Best Integration)**
- Automatic daily syncing
- Integrated with Home Assistant
- Professional approach

**Steps**:
1. Create shell_command in configuration.yaml (see above)
2. Create automation to run shell_command daily
3. Test with manual trigger
4. Automatic syncing afterwards

---

## Verification Checklist

After pushing files to GitHub, verify:

- [ ] Repository at https://github.com/Alvin366/SmartHeating/
- [ ] All 11 documentation files in `/docs/`
- [ ] All 8 automation files in `/automations/`
- [ ] All 4 workflows in `/.github/workflows/`
- [ ] All configuration files visible
- [ ] README.md displays correctly
- [ ] .gitignore is present
- [ ] VERSION file shows 0.1.0
- [ ] First commit message appears in history

---

## Troubleshooting

### "Files not appearing on GitHub after upload"
- Refresh the page (Ctrl+Shift+R)
- Check that files weren't filtered by .gitignore
- Verify upload was successful (no error messages)

### "Commit failed - authentication error"
- Verify personal access token is valid
- Check token has 'repo' scope enabled
- Try different authentication method

### "Some files missing after upload"
- Upload files in smaller batches
- Check file naming (no special characters)
- Verify file paths are correct

---

## Next Steps After Push

1. **Verify files on GitHub**
   - Go to: https://github.com/Alvin366/SmartHeating
   - Confirm all files visible

2. **Create develop branch** (if not exists)
   - GitHub repo → Branches → New branch
   - Name: `develop`
   - From: `main`

3. **Create feature branch for Sprint 1**
   - Clone: `git clone https://github.com/Alvin366/SmartHeating.git`
   - Create branch: `git checkout -b feature/heating-activation`
   - Start implementation

4. **Begin Sprint 1**
   - Review: `docs/OFFICE_HEATING_AUTOMATION_PLAN.md`
   - Implement: `automations/heating_activation.yaml`
   - Test: TC-HEAT-001 to TC-HEAT-005

---

## Support

For issues during push:

1. Check GitHub status: https://www.githubstatus.com
2. Verify account access: https://github.com/settings/repositories
3. Check integration logs in Home Assistant
4. Review GitHub documentation: https://docs.github.com

---

**Ready to push? Choose your method above and follow the steps!**

Recommended: **GitHub Web Interface** (easiest) → ~10 minutes to complete
