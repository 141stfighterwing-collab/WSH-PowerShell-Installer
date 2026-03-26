# WSH Extended Installer with Validation & UI Testing

A production-style, fully automated PowerShell installer for deploying WSH (Weavenote Self Hosted) using Docker on Windows 11, with comprehensive validation, functional testing, and Playwright UI testing with screenshot capture.

## 🎯 One-Click Installation (Windows 11)

```powershell
# Download and run the extended installer
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/141stfighterwing-collab/WSH-PowerShell-Installer/main/Install-WSH-Extended.ps1" -OutFile "Install-WSH-Extended.ps1"

# Run with all tests and screenshots
.\Install-WSH-Extended.ps1
```

---

## 📋 Deployment Phases

The extended installer automates deployment in **10 phases**:

| Phase | Step | Description | Duration |
|-------|------|-------------|----------|
| 1 | Prerequisites Check | Docker, Node.js, ports, permissions | ~30s |
| 2 | Environment Preparation | Directories, volumes, network | ~15s |
| 3 | Configuration Generation | .env, docker-compose, Playwright scripts | ~10s |
| 4 | Database Deployment | PostgreSQL container, health checks | ~60s |
| 5 | Application Deployment | WSH app container, validation | ~120s |
| 6 | Health Validation | Container status, HTTP endpoints, DB | ~30s |
| 7 | Functional Testing | API endpoints, login, responses | ~30s |
| 8 | UI Testing Setup | Node.js, Playwright, browsers | ~120s |
| 9 | Playwright UI Tests | Full UI test suite with screenshots | ~180s |
| 10 | Report Generation | HTML report with all results | ~5s |

**Total Duration**: 8-12 minutes (depending on system)

---

## 🚀 Installation Options

### Basic Installation
```powershell
.\Install-WSH-Extended.ps1
```

### With pgAdmin
```powershell
.\Install-WSH-Extended.ps1 -EnablePgAdmin
```

### Skip UI Tests (Validation Only)
```powershell
.\Install-WSH-Extended.ps1 -SkipUITests
```

### With AI API Key for Testing
```powershell
.\Install-WSH-Extended.ps1 -AIApiKey "your-gemini-api-key"
```

### Custom Installation Path
```powershell
.\Install-WSH-Extended.ps1 -InstallPath "D:\WSH" -AppPort 8080
```

### All Options
```powershell
.\Install-WSH-Extended.ps1 `
    -InstallPath "C:\Apps\WSH" `
    -AppPort 3000 `
    -DatabasePort 5432 `
    -EnablePgAdmin `
    -AIApiKey "your-api-key" `
    -TestTimeout 180
```

---

## ✅ Validation & Testing Features

### Post-Deployment Validation
- ✅ Docker container health verification
- ✅ PostgreSQL readiness checks
- ✅ Application HTTP endpoint testing
- ✅ Database connectivity verification
- ✅ Retry with exponential backoff

### Functional Testing
- ✅ API endpoint testing (health, auth, notes, folders)
- ✅ Login functionality testing
- ✅ Response time measurement
- ✅ HTTP status code validation

### Playwright UI Testing
- ✅ Homepage loads successfully
- ✅ Login page accessibility
- ✅ Login with credentials
- ✅ Dashboard/Notes page rendering
- ✅ New note button functionality
- ✅ Navigation menu verification
- ✅ Dark mode toggle testing
- ✅ Mobile responsiveness (375x667)
- ✅ UI element capture
- ✅ Error page (404) handling
- ✅ Button functionality tests

### Screenshot Capture
- ✅ Full-page screenshots for all tests
- ✅ Element-specific screenshots
- ✅ Error state screenshots
- ✅ Mobile view screenshots
- ✅ Organized by timestamp

---

## 📸 Screenshot Structure

```
C:\Users\<User>\WSH\screenshots\
└── 2025-03-26T12-30-45\
    ├── 01-homepage.png
    ├── 02-login-page.png
    ├── 03-login-filled.png
    ├── 03-after-login.png
    ├── 04-dashboard.png
    ├── 05-create-note-form.png
    ├── 06-navigation.png
    ├── 07-theme-dark.png
    ├── 08-mobile-view.png
    ├── 09-header.png
    ├── 10-error-page.png
    └── ... (more screenshots)
```

---

## 📊 Validation Report

The installer generates a comprehensive HTML report with:

- **Summary Statistics**: Pass/Fail counts, duration
- **Test Categories**: Deployment, Container, Database, API, UI
- **Individual Test Results**: Status, message, duration
- **Screenshot Gallery**: All captured screenshots
- **File Locations**: Paths to all important files

**Report Location**: `%USERPROFILE%\WSH\wsh-validation-report.html`

---

## 📁 Folder Structure

```
C:\Users\<User>\WSH\
├── docker-compose.yml        # Docker configuration
├── .env                      # Environment variables
├── wsh-install.log           # Installation log
├── wsh-validation-report.html # HTML test report
├── config\
│   └── init-db.sql          # Database init script
├── tests\
│   ├── package.json         # Node.js dependencies
│   ├── playwright.config.js # Playwright configuration
│   ├── ui-tests.spec.js     # UI test suite
│   └── screenshot-runner.js # Standalone screenshot tool
├── screenshots\              # UI test screenshots
│   └── <timestamp>\
├── reports\                  # Test reports
│   ├── playwright-report\   # Playwright HTML report
│   ├── test-results.json    # JSON test results
│   └── junit-results.xml    # JUnit format results
├── uploads\                  # User uploaded files
├── logs\                     # Application logs
└── backups\                  # Database backups
```

---

## 🔧 Prerequisites

| Requirement | Minimum | Verification |
|-------------|---------|--------------|
| Windows 11 | Build 22000+ | `winver` |
| PowerShell | 5.1+ | `$PSVersionTable.PSVersion` |
| Docker Desktop | 4.0+ | `docker version` |
| RAM | 8GB | Task Manager |
| Disk | 5GB | File Explorer |

**Node.js is auto-installed if not present** (via winget or chocolatey)

---

## 📝 Parameters Reference

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-InstallPath` | Installation directory | `%USERPROFILE%\WSH` |
| `-AppName` | Application name | WSH - Weavenote Self Hosted |
| `-AppPort` | Application port | 3000 |
| `-DatabasePort` | PostgreSQL port | 5432 |
| `-PgAdminPort` | pgAdmin port | 5050 |
| `-EnablePgAdmin` | Enable pgAdmin container | False |
| `-SkipPortCheck` | Skip port check | False |
| `-Force` | Overwrite existing | False |
| `-SkipUITests` | Skip Playwright tests | False |
| `-AIApiKey` | Gemini API key | "" |
| `-TestTimeout` | Test timeout (seconds) | 120 |
| `-Uninstall` | Remove installation | False |
| `-RemoveData` | Remove all data | False |

---

## 🧪 Running Tests Manually

### Run All Playwright Tests
```powershell
cd C:\Users\<User>\WSH\tests
npm test
```

### Run Specific Test File
```powershell
npx playwright test ui-tests.spec.js
```

### Run in Headed Mode (Visible Browser)
```powershell
npm run test:headed
```

### Run Debug Mode
```powershell
npm run test:debug
```

### Capture Screenshots Only
```powershell
npm run test:screenshot
```

### View Playwright Report
```powershell
npm run report
```

---

## 🔍 Troubleshooting

### Container Won't Start
```powershell
# Check logs
docker logs wsh-app
docker logs wsh-postgres

# Restart containers
docker-compose -f C:\Users\<User>\WSH\docker-compose.yml restart
```

### Node.js Not Installing
```powershell
# Manual install
winget install OpenJS.NodeJS.LTS

# Or via Chocolatey
choco install nodejs-lts -y
```

### Playwright Browser Issues
```powershell
cd C:\Users\<User>\WSH\tests
npx playwright install chromium
```

### Port Conflicts
```powershell
# Find process
netstat -ano | findstr :3000

# Kill process
taskkill /PID <pid> /F
```

---

## 📤 Uninstallation

### Remove Containers (Keep Data)
```powershell
.\Install-WSH-Extended.ps1 -Uninstall
```

### Remove Everything
```powershell
.\Install-WSH-Extended.ps1 -Uninstall -RemoveData
```

### Manual Cleanup
```powershell
docker-compose -f C:\Users\<User>\WSH\docker-compose.yml down -v
docker volume rm wsh_postgres_data
docker network rm wsh-network
Remove-Item -Recurse -Force C:\Users\<User>\WSH
```

---

## 🔐 Security Notes

1. **Change default credentials** immediately after installation
2. **Generate new JWT secret** for production
3. **Configure HTTPS** via reverse proxy
4. **Review .env file** for sensitive values
5. **Restrict file permissions** on installation directory

---

## 📦 Files Included

| File | Description |
|------|-------------|
| `Install-WSH-Extended.ps1` | Main extended installer |
| `docker-compose.yml` | Standalone Docker config |
| `.env.example` | Environment template |
| `init-db.sql` | Database init script |
| `tests/package.json` | Node.js dependencies |
| `tests/playwright.config.js` | Playwright configuration |
| `tests/ui-tests.spec.js` | UI test suite |
| `tests/screenshot-runner.js` | Screenshot tool |
| `VERIFICATION.md` | Verification checklist |
| `README.md` | This documentation |

---

## 🎬 Example Output

```
================================================================================
                     WSH EXTENDED INSTALLER v2.0.0
              Weavenote Self Hosted - Docker Deployment with Testing
================================================================================

Installation Path: C:\Users\User\WSH
Application Port:  3000
Database Port:     5432

┌─────────────────────────────────────────────────────────────────┐
│  STEP 1/10: Prerequisites Check                                 │
│                                                                 │
│  Progress: [████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 20% │
└─────────────────────────────────────────────────────────────────┘

  ✓ Docker Desktop is installed and running
  ✓ Docker Compose v2 available
  ✓ Node.js installed: v20.10.0
  ✓ Port 3000 is available
  ✓ Port 5432 is available

...

┌─────────────────────────────────────────────────────────────────┐
│  STEP 7/10: Functional Testing                                  │
└─────────────────────────────────────────────────────────────────┘

  ✓ API Health Check: HTTP 200 (45ms)
  ✓ Auth Endpoint: HTTP 401 (expected)
  ✓ Notes List: HTTP 401 (expected)
  ✓ Login API: HTTP 200 (123ms)

================================================================================
                    DEPLOYMENT SUCCESSFUL
================================================================================

  Test Results Summary:
  ────────────────────────────────────────────────────────────────
  Deployment:        PASSED
  Container Health:  PASSED
  Database Health:   PASSED
  API Tests:         8/8 passed
  UI Tests:          10/10 passed
  Screenshots:       15 captured
```

---

## 📞 Support

- **GitHub**: https://github.com/141stfighterwing-collab/WSH
- **Issues**: https://github.com/141stfighterwing-collab/WSH-PowerShell-Installer/issues

---

## 📄 License

MIT License - See repository for details.
