# Local Development Setup Guide

This guide will walk you through setting up GitHub Readme Stats for local development and testing.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### Required Software

- **Node.js**: Version 22 or higher (required by package.json engines)
  - Check version: `node --version`
  - Download: [nodejs.org](https://nodejs.org/)

- **npm**: Usually comes with Node.js
  - Check version: `npm --version`

- **Git**: For version control
  - Check version: `git --version`
  - Download: [git-scm.com](https://git-scm.com/)

- **Vercel CLI**: Required for local development
  - Installation: `npm install -g vercel`
  - Check version: `vercel --version`

### Recommended Tools

- **VS Code**: With recommended extensions for JavaScript development
- **GitHub Account**: To test with your own profile
- **Vercel Account**: Free account at [vercel.com](https://vercel.com/)

## Initial Setup

### 1. Clone the Repository

```bash
# If you're contributing, fork the repo first, then:
git clone https://github.com/YOUR_USERNAME/github-readme-stats.git
cd github-readme-stats

# Or clone the original repository:
git clone https://github.com/anuraghazra/github-readme-stats.git
cd github-readme-stats
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required dependencies including:

- `axios` - HTTP client for API requests
- `dotenv` - Environment variable management
- `jest` - Testing framework
- `eslint` - Code linting
- And many others...

### 3. Set Up Vercel CLI

Initialize Vercel in your project directory:

```bash
vercel
```

Follow the prompts:

1. Set up and deploy: **Y**
2. Which scope: Choose your Vercel account
3. Link to existing project: **N**
4. Project name: Accept default or customize
5. In which directory is your code: `.` (current directory)

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```bash
touch .env
```

Add the following content to `.env`:

```env
# Disable caching for local development
NODE_ENV=development

# Optional: Add your GitHub Personal Access Token (PAT) for higher rate limits
# PAT_1=your_github_personal_access_token_here
```

#### Creating a GitHub Personal Access Token (Optional but Recommended)

While optional for development, a PAT gives you higher rate limits:

1. Go to [GitHub Settings → Developer Settings → Personal Access Tokens → Tokens (classic)](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Give it a descriptive name (e.g., "GitHub Readme Stats Dev")
4. Select scopes:
   - `repo` (all sub-scopes)
   - `read:user`
5. Click "Generate token"
6. Copy the token and add it to your `.env` file as `PAT_1`

> **Security Note**: Never commit your `.env` file to version control. It's already in `.gitignore`.

## Running the Application Locally

### Start the Development Server

```bash
vercel dev
```

The server will start at `http://localhost:3000`

You should see output similar to:

```
Vercel CLI 28.x.x
> Ready! Available at http://localhost:3000
```

### Test the API Endpoints

Open your browser or use curl to test:

#### Stats Card

```
http://localhost:3000/api?username=anuraghazra
```

#### Top Languages

```
http://localhost:3000/api/top-langs?username=anuraghazra
```

#### Repo Pin

```
http://localhost:3000/api/pin?username=anuraghazra&repo=github-readme-stats
```

#### Gist Card

```
http://localhost:3000/api/gist?id=bbfce31e0217a3689c8d961a356cb10d
```

#### WakaTime Stats

```
http://localhost:3000/api/wakatime?username=ffflabs
```

## Development Workflow

### Project Structure

```
github-readme-stats/
├── api/                    # API endpoint handlers
│   ├── index.js           # Stats card endpoint
│   ├── top-langs.js       # Top languages endpoint
│   ├── pin.js             # Repository pin endpoint
│   ├── gist.js            # Gist card endpoint
│   └── wakatime.js        # WakaTime endpoint
├── src/
│   ├── cards/             # Card rendering logic
│   ├── common/            # Shared utilities
│   │   ├── Card.js        # Base card class
│   │   ├── cache.js       # Caching logic
│   │   ├── error.js       # Error handling
│   │   └── ...
│   ├── fetchers/          # GitHub API data fetchers
│   └── translations.js    # i18n translations
├── tests/                 # Test files
├── themes/                # Theme definitions
├── scripts/               # Utility scripts
└── vercel.json           # Vercel configuration
```

### Making Changes

1. **Create a feature branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** in the appropriate files

3. **Test your changes** locally using `vercel dev`

4. **Run tests** (see Testing section below)

5. **Format code**:

   ```bash
   npm run format
   ```

6. **Lint your code**:

   ```bash
   npm run lint
   ```

## Testing

### Run All Tests

```bash
npm test
```

This runs the full test suite with coverage reporting.

### Watch Mode (for active development)

```bash
npm run test:watch
```

Tests will automatically re-run when you save files.

### Update Snapshots

If you've intentionally changed visual output:

```bash
npm run test:update:snapshot
```

### End-to-End Tests

```bash
npm run test:e2e
```

### Run Benchmarks

```bash
npm run bench
```

### Test Coverage

After running tests, view the coverage report:

```bash
open coverage/lcov-report/index.html
```

## Debugging

### VS Code Debugging

1. **Attach to Process**:
   - Start the dev server: `vercel dev`
   - In VS Code, press F5 or use Debug → Start Debugging
   - Select "Node.js: Attach to Process"
   - Select the Vercel process

2. **Jest Extension**:
   - Install [VSCode Jest extension](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)
   - Tests will run automatically and show inline results

### Console Debugging

Add `console.log` statements in your code and view output in the terminal where `vercel dev` is running.

### Network Debugging

Use browser DevTools Network tab to inspect API requests and responses:

1. Open DevTools (F12)
2. Go to Network tab
3. Visit `http://localhost:3000/api?username=YOUR_USERNAME`
4. Inspect the request/response

## Common Development Tasks

### Preview a Theme

```bash
npm run preview-theme -- --theme THEME_NAME
```

### Generate Theme Documentation

```bash
npm run theme-readme-gen
```

### Generate Language Colors JSON

```bash
npm run generate-langs-json
```

### Format All Code

```bash
npm run format
```

### Check Formatting

```bash
npm run format:check
```

## Troubleshooting

### Port 3000 Already in Use

```bash
# Find and kill the process using port 3000
# macOS/Linux:
lsof -ti:3000 | xargs kill -9

# Or use a different port:
vercel dev --listen 3001
```

### Module Not Found Errors

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Vercel CLI Issues

```bash
# Logout and login again
vercel logout
vercel login

# Or reinstall Vercel CLI
npm uninstall -g vercel
npm install -g vercel
```

### Rate Limit Errors

If you see rate limit errors:

1. Add a GitHub PAT to your `.env` file (see Configuration section)
2. Make sure `NODE_ENV=development` is set (disables caching for faster iteration)
3. Wait a few minutes for GitHub's rate limit to reset

### Tests Failing

```bash
# Clear Jest cache
npm test -- --clearCache

# Update snapshots if visual changes are intentional
npm run test:update:snapshot
```

### ESLint Errors

```bash
# Auto-fix fixable issues
npm run lint -- --fix

# Check specific files
npm run lint -- path/to/file.js
```

## Performance Tips

### Speed Up Development

1. **Use caching**: Remove `NODE_ENV=development` from `.env` after initial testing
2. **Focus tests**: Use `test.only()` to run specific tests during development
3. **Limit languages**: Use `langs_count` parameter to reduce API calls

### Optimize API Calls

When testing locally, use realistic test cases but avoid:

- Testing with users who have thousands of repositories
- Making rapid repeated requests
- Testing without any caching

## Hot Reloading

Vercel dev supports hot reloading:

- Changes to API files (`api/*.js`) will reload automatically
- Changes to source files (`src/**`) will reload automatically
- No need to restart the server for code changes

## Environment Variables for Development

Available environment variables:

```env
# Required for development
NODE_ENV=development

# Optional - GitHub PAT for higher rate limits
PAT_1=ghp_your_token_here

# Optional - Additional PATs for even higher limits
PAT_2=ghp_another_token

# Optional - Custom cache duration (seconds)
CACHE_SECONDS=1800

# Optional - Whitelist specific users
WHITELIST=user1,user2,user3

# Optional - Whitelist specific gists
GIST_WHITELIST=gist_id_1,gist_id_2

# Optional - Exclude specific repositories
EXCLUDE_REPO=repo1,repo2
```

## Next Steps

Once you have your local environment running:

1. ✅ Read [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines
2. ✅ Check [open issues](https://github.com/anuraghazra/github-readme-stats/issues) for things to work on
3. ✅ Review the [full README](./readme.md) for API documentation
4. ✅ When ready to deploy, see [DEPLOYMENT.md](./DEPLOYMENT.md)

## Getting Help

- 💬 [GitHub Discussions](https://github.com/anuraghazra/github-readme-stats/discussions) - Ask questions
- 🐛 [GitHub Issues](https://github.com/anuraghazra/github-readme-stats/issues) - Report bugs
- 📖 [FAQ](https://github.com/anuraghazra/github-readme-stats/discussions/1770) - Common questions

---

Happy coding! 🚀
