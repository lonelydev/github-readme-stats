# Deployment Guide

This guide covers deploying your own instance of GitHub Readme Stats to various platforms. Deploying your own instance gives you higher rate limits, the ability to show private repository stats, and full control over the service.

## Why Deploy Your Own Instance?

Deploy your own instance if you need:

- ✅ **Private repository stats** - Show statistics from private repositories
- ✅ **Higher rate limits** - No more sharing the 5,000 requests/hour limit
- ✅ **Custom caching** - Configure cache duration to your needs
- ✅ **Whitelisting** - Restrict access to specific users or gists
- ✅ **Guaranteed uptime** - Don't rely on the public instance
- ✅ **Custom branding** - Modify the service for your organization

## Before You Begin

### Prerequisites

- ✅ GitHub account
- ✅ GitHub Personal Access Token (PAT)
- ✅ Account on your chosen deployment platform (Vercel, Render, Railway, etc.)

### Create Your GitHub Personal Access Token

You'll need a GitHub PAT for your deployment to access the GitHub API.

#### Classic Token (Recommended for full features)

1. Go to [GitHub Settings → Developer Settings → Personal Access Tokens → Tokens (classic)](https://github.com/settings/tokens)
2. Click **Generate new token → Generate new token (classic)**
3. Give it a descriptive name (e.g., "GitHub Readme Stats Production")
4. Set expiration (recommend: No expiration or 1 year)
5. Select the following scopes:
   - ✅ `repo` (all sub-scopes) - Required for private repo stats
   - ✅ `read:user` - Required for user information
6. Click **Generate token**
7. **Important**: Copy the token immediately (you won't see it again!)

#### Fine-Grained Token (Limited features)

> **Note**: Fine-grained tokens have limitations - they only count public commits and issues from your own repositories.

1. Go to [GitHub Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens](https://github.com/settings/tokens?type=beta)
2. Click **Generate new token**
3. Configure:
   - **Token name**: "GitHub Readme Stats Production"
   - **Expiration**: Choose your preference
   - **Repository access**: Select "All repositories"
4. Set **Repository permissions**:
   - ✅ Commit statuses: Read-only
   - ✅ Contents: Read-only
   - ✅ Issues: Read-only
   - ✅ Metadata: Read-only
   - ✅ Pull requests: Read-only
5. Click **Generate token** and copy it

## Deployment Options

### Option 1: Deploy to Vercel (Recommended)

Vercel is the recommended platform as the project is optimized for it.

#### Quick Deploy

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/import/project?template=https://github.com/anuraghazra/github-readme-stats)

#### Step-by-Step Vercel Deployment

1. **Fork the repository**
   - Go to [github-readme-stats](https://github.com/anuraghazra/github-readme-stats)
   - Click **Fork** in the top-right corner

2. **Create Vercel account**
   - Go to [vercel.com](https://vercel.com/)
   - Sign up or log in with GitHub

3. **Import your fork**
   - From your [Vercel dashboard](https://vercel.com/dashboard)
   - Click **Add New... → Project**
   - Click **Continue with GitHub**
   - Find and import your forked `github-readme-stats` repository

4. **Configure environment variables**
   - Before deploying, add environment variables:
   - Click **Environment Variables** section
   - Add your variables:

   ```text
   Name: PAT_1
   Value: ghp_your_github_personal_access_token
   Environment: Production, Preview, Development
   ```

   Optional variables:

   ```text
   CACHE_SECONDS=21600
   WHITELIST=user1,user2
   GIST_WHITELIST=gist_id1,gist_id2
   EXCLUDE_REPO=repo1,repo2
   FETCH_MULTI_PAGE_STARS=true
   ```

5. **Deploy**
   - Click **Deploy**
   - Wait for deployment to complete (usually 1-2 minutes)

6. **Get your deployment URL**
   - Your deployment will be available at: `https://your-project-name.vercel.app`
   - You can also add a custom domain in Vercel settings

7. **Test your deployment**

   Visit:

   ```text
   https://your-project-name.vercel.app/api?username=YOUR_GITHUB_USERNAME
   ```

#### Video Tutorial

📹 [Step-by-step video tutorial by @codeSTACKr](https://youtu.be/n6d4KHSKqGk?t=107)

### Option 2: Deploy to Other Platforms

GitHub Readme Stats can be deployed to any platform that supports Node.js applications.

#### Preparation Steps (for all platforms)

1. **Fork the repository**

2. **Modify `package.json`**

   Move `express` from `devDependencies` to `dependencies`:

   ```json
   {
     "dependencies": {
       "axios": "^1.13.1",
       "dotenv": "^17.2.3",
       "emoji-name-map": "^2.0.3",
       "express": "^5.1.0",
       "github-username-regex": "^1.0.0",
       "word-wrap": "^1.2.5"
     }
   }
   ```

3. **Update entry point** (if needed)

   Set entry point to `express.js` in `package.json`:

   ```json
   {
     "main": "express.js"
   }
   ```

4. **Commit changes**

   ```bash
   git add package.json
   git commit -m "Prepare for deployment to non-Vercel platform"
   git push
   ```

#### Deploy to Render

1. Go to [render.com](https://render.com/) and sign up/log in
2. Click **New +** → **Web Service**
3. Connect your GitHub repository
4. Configure:
   - **Name**: `github-readme-stats`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node express.js`
5. Add environment variables (same as Vercel section)
6. Click **Create Web Service**
7. Your service will be available at: `https://your-service.onrender.com`

#### Deploy to Railway

1. Go to [railway.app](https://railway.app/) and sign up/log in
2. Click **New Project** → **Deploy from GitHub repo**
3. Select your forked repository
4. Railway will auto-detect the Node.js project
5. Add environment variables in the **Variables** tab
6. Your service will be available at the generated Railway URL

#### Deploy to Fly.io

1. Install Fly CLI: `curl -L https://fly.io/install.sh | sh`
2. Log in: `fly auth login`
3. Create `fly.toml` in your project root:

   ```toml
   app = "your-app-name"

   [build]
     builtin = "node"

   [env]
     PORT = "8080"

   [[services]]
     internal_port = 8080
     protocol = "tcp"

     [[services.ports]]
       handlers = ["http"]
       port = 80

     [[services.ports]]
       handlers = ["tls", "http"]
       port = 443
   ```

4. Deploy:

   ```bash
   fly launch
   fly secrets set PAT_1=your_github_token
   fly deploy
   ```

#### Deploy to Heroku

1. Install Heroku CLI
2. Log in: `heroku login`
3. Create app:

   ```bash
   heroku create your-app-name
   ```

4. Set environment variables:

   ```bash
   heroku config:set PAT_1=your_github_token
   ```

5. Deploy:

   ```bash
   git push heroku master
   ```

### Option 3: Self-Hosted (Docker)

You can also run the service using Docker:

1. **Create Dockerfile**:

   ```dockerfile
   FROM node:22-alpine

   WORKDIR /app

   COPY package*.json ./
   RUN npm ci --only=production

   COPY . .

   ENV PORT=8080
   EXPOSE 8080

   CMD ["node", "express.js"]
   ```

2. **Build and run**:

   ```bash
   docker build -t github-readme-stats .
   docker run -p 8080:8080 -e PAT_1=your_token github-readme-stats
   ```

3. **Or use Docker Compose**:

   Create `docker-compose.yml`:

   ```yaml
   version: '3.8'
   services:
     app:
       build: .
       ports:
         - "8080:8080"
       environment:
         - PAT_1=${PAT_1}
         - CACHE_SECONDS=21600
       restart: unless-stopped
   ```

   Run:

   ```bash
   docker-compose up -d
   ```

## Environment Variables Reference

Configure these environment variables in your deployment:

### Required

| Variable | Description | Example |
|----------|-------------|---------|
| `PAT_1` | Your GitHub Personal Access Token | `ghp_abc123...` |

### Optional

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `CACHE_SECONDS` | Cache duration in seconds (min: 21600, max: 86400) | `21600` | `43200` |
| `WHITELIST` | Comma-separated list of allowed GitHub usernames | None | `user1,user2` |
| `GIST_WHITELIST` | Comma-separated list of allowed gist IDs | None | `abc123,def456` |
| `EXCLUDE_REPO` | Comma-separated list of repositories to exclude from stats | None | `repo1,repo2` |
| `FETCH_MULTI_PAGE_STARS` | Fetch all starred repos for accurate star counts | `false` | `true` |

### Multiple PATs (Advanced)

For even higher rate limits, add multiple tokens:

```env
PAT_1=ghp_token_one
PAT_2=ghp_token_two
PAT_3=ghp_token_three
```

The service will rotate between tokens automatically.

## Post-Deployment

### 1. Verify Your Deployment

Test all endpoints:

```bash
# Stats card
curl https://your-domain.com/api?username=YOUR_USERNAME

# Top languages
curl https://your-domain.com/api/top-langs?username=YOUR_USERNAME

# Pin card
curl https://your-domain.com/api/pin?username=YOUR_USERNAME&repo=REPO_NAME

# Gist card
curl https://your-domain.com/api/gist?id=GIST_ID

# WakaTime
curl https://your-domain.com/api/wakatime?username=YOUR_WAKATIME_USERNAME
```

### 2. Update Your READMEs

Replace `github-readme-stats.vercel.app` with your deployment URL:

```markdown
![GitHub Stats](https://your-domain.com/api?username=YOUR_USERNAME&show_icons=true)
```

### 3. Set Up Custom Domain (Optional)

#### Vercel Custom Domain

1. Go to your project settings in Vercel
2. Click **Domains**
3. Add your custom domain
4. Follow DNS configuration instructions
5. Wait for DNS propagation (can take up to 48 hours)

#### Other Platforms

Most platforms have similar custom domain features in their settings/dashboard.

### 4. Monitor Your Instance

#### Check Rate Limit Status

You can check the rate limit status endpoint (if implemented):

```bash
curl https://your-domain.com/api/status/pat-info
```

#### Vercel Analytics

Enable analytics in your Vercel project settings to monitor:

- Request volume
- Response times
- Error rates
- Geographic distribution

#### Custom Monitoring

Consider adding:

- **Uptime monitoring**: Use services like UptimeRobot or Pingdom
- **Error tracking**: Integrate Sentry or similar
- **Logs**: Check platform logs regularly

## Keeping Your Deployment Updated

Your instance won't automatically update when the main repository updates. Here's how to keep it current:

### Manual Update

1. **Sync your fork with upstream**:

   ```bash
   # Add upstream remote (first time only)
   git remote add upstream https://github.com/anuraghazra/github-readme-stats.git

   # Fetch upstream changes
   git fetch upstream

   # Merge changes
   git checkout master
   git merge upstream/master

   # Push to your fork
   git push origin master
   ```

2. **Vercel will auto-deploy** the changes

### Automated Updates (GitHub Actions)

Use the [Pull](https://github.com/wei/pull) GitHub App:

1. Install it on your fork
2. It will automatically create PRs when upstream updates
3. Review and merge the PRs
4. Deployment happens automatically

Or create `.github/workflows/sync.yml`:

```yaml
name: Sync Fork

on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Sync fork
        run: |
          git remote add upstream https://github.com/anuraghazra/github-readme-stats.git
          git fetch upstream
          git checkout master
          git merge upstream/master
          git push origin master
```

## Troubleshooting

### Deployment Fails

- ✅ Check Node.js version requirement (22+)
- ✅ Verify all required dependencies are in `package.json`
- ✅ Check platform logs for specific errors
- ✅ Ensure `express` is in `dependencies` (not `devDependencies`)

### Cards Not Loading

- ✅ Verify PAT_1 environment variable is set correctly
- ✅ Check that your PAT has the required scopes
- ✅ Test the API endpoint directly in browser
- ✅ Check platform logs for errors

### Rate Limit Errors

- ✅ Verify your PAT is valid and not expired
- ✅ Add multiple PATs (PAT_1, PAT_2, etc.)
- ✅ Check GitHub API rate limit status
- ✅ Increase CACHE_SECONDS to reduce API calls

### Private Stats Not Showing

- ✅ Ensure you're using a Classic PAT (not fine-grained)
- ✅ Verify the PAT has `repo` scope enabled
- ✅ Confirm the PAT is from the correct GitHub account

### Vercel Function Timeout

- ✅ Increase `maxDuration` in `vercel.json` (Pro plan only)
- ✅ Keep value under 30 seconds to prevent memory issues
- ✅ Use caching to reduce processing time

## Security Best Practices

1. **Protect Your PAT**
   - Never commit PATs to git
   - Use environment variables only
   - Rotate PATs periodically

2. **Use Whitelisting** (if serving limited users)

   ```env
   WHITELIST=user1,user2,user3
   ```

3. **Monitor Usage**
   - Set up alerts for unusual activity
   - Review logs regularly
   - Monitor API rate limit usage

4. **Keep Dependencies Updated**

   ```bash
   npm audit
   npm update
   ```

## Cost Considerations

### Free Tier Limits

- **Vercel Free**: 100 GB bandwidth, serverless functions
- **Render Free**: 750 hours/month, apps sleep after inactivity
- **Railway Free**: $5 monthly credit
- **Fly.io Free**: 3 shared VMs, 160GB bandwidth

### When You Might Need to Pay

- High traffic (>100k requests/month)
- Need always-on service (no cold starts)
- Multiple projects on the same platform
- Custom features requiring more resources

Most personal use cases fit within free tiers!

## Support & Resources

- 📚 [Main Documentation](./readme.md)
- 🛠️ [Setup Guide](./SETUP.md)
- 💬 [GitHub Discussions](https://github.com/anuraghazra/github-readme-stats/discussions)
- 🐛 [Report Issues](https://github.com/anuraghazra/github-readme-stats/issues)

---

Happy deploying! 🚀
