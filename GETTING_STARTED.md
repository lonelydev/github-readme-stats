# Getting Started with GitHub Readme Stats

## What is GitHub Readme Stats?

GitHub Readme Stats is a dynamic card generator service that creates beautiful, customizable cards displaying your GitHub statistics. These cards can be embedded directly in your GitHub profile README or any other markdown file.

The application generates various types of cards:

- **Stats Card**: Shows your GitHub statistics including stars, commits, PRs, issues, and contributions
- **Top Languages Card**: Displays the programming languages you use most
- **Repo Pin Card**: Creates cards for pinning specific repositories
- **Gist Pin Card**: Generates cards for your GitHub gists
- **WakaTime Card**: Shows your coding activity from WakaTime

## Features

✨ **Dynamic & Real-time**: Cards are generated on-the-fly with your latest GitHub data  
🎨 **Highly Customizable**: Choose from 30+ built-in themes or create your own with custom colors  
🌍 **Multi-language Support**: Available in 40+ languages  
📊 **Multiple Layouts**: Different layout options for different use cases  
🔒 **Privacy-Focused**: Public instance only shows public stats; deploy your own for private stats  
⚡ **Fast & Cached**: Intelligent caching reduces API calls and improves performance

## Quick Start

### Using the Public Instance

The simplest way to use GitHub Readme Stats is through the public Vercel instance at `https://github-readme-stats.vercel.app`.

#### 1. Basic Stats Card

Add this to your README.md (replace `YOUR_USERNAME` with your GitHub username):

```markdown
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME)
```

#### 2. Top Languages Card

```markdown
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME)
```

#### 3. Pin a Repository

```markdown
![Repo Card](https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=REPO_NAME)
```

### Example Output

When you add the stats card to your profile, you'll see something like this:

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=anuraghazra&show_icons=true&theme=radical)

## Customization Basics

### Themes

Choose from 30+ built-in themes using the `theme` parameter:

```markdown
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&theme=dark)
```

Popular themes: `dark`, `radical`, `merko`, `gruvbox`, `tokyonight`, `onedark`, `cobalt`, `synthwave`, `dracula`

### Show Icons

```markdown
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true)
```

### Hide Specific Stats

```markdown
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&hide=issues,contribs)
```

### Custom Colors

```markdown
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&title_color=ff6b6b&text_color=ffffff&bg_color=0d1117)
```

## Common Use Cases

### Personal GitHub Profile

Add stats cards to your GitHub profile README (`YOUR_USERNAME/YOUR_USERNAME` repository):

```markdown
# Hi, I'm [Your Name] 👋

## 📊 GitHub Statistics

![Your GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=radical)

## 💻 Top Languages

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact)
```

### Project Documentation

Pin important repositories in project documentation:

```markdown
## Related Projects

[![Repo 1](https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=repo-name-1)](https://github.com/YOUR_USERNAME/repo-name-1)
[![Repo 2](https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=repo-name-2)](https://github.com/YOUR_USERNAME/repo-name-2)
```

### Portfolio Websites

Embed cards in your portfolio using HTML:

```html
<img src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=transparent" alt="GitHub Stats">
```

## Rate Limiting

> **Important**: The public instance has rate limits due to GitHub API restrictions (5,000 requests per hour).

If you use this service frequently or want to display private repository stats, consider [deploying your own instance](./DEPLOYMENT.md).

## When to Deploy Your Own Instance

You should deploy your own instance if you:

- ✅ Want to include private repository statistics
- ✅ Need more than the public rate limit allows
- ✅ Require custom cache durations
- ✅ Want to whitelist specific users/gists
- ✅ Need guaranteed uptime for production use

## Next Steps

- 📚 **Advanced Usage**: See the full [README.md](./readme.md) for all customization options
- 🛠️ **Local Development**: Check [SETUP.md](./SETUP.md) to run the project locally
- 🚀 **Deploy Your Own**: Follow [DEPLOYMENT.md](./DEPLOYMENT.md) to deploy your instance
- 🤝 **Contributing**: Read [CONTRIBUTING.md](./CONTRIBUTING.md) to contribute to the project

## Support

- 💬 [Discussions](https://github.com/anuraghazra/github-readme-stats/discussions) - Ask questions and share ideas
- 🐛 [Issues](https://github.com/anuraghazra/github-readme-stats/issues) - Report bugs or request features
- 📖 [FAQ](https://github.com/anuraghazra/github-readme-stats/discussions/1770) - Common questions and answers

## Resources

- [Full Documentation](./readme.md)
- [Theme Gallery](./themes/README.md)
- [API Reference](./readme.md#common-options)
- [Video Tutorial](https://youtu.be/n6d4KHSKqGk?t=107) by @codeSTACKr

---

Made with ❤️ by [Anurag Hazra](https://github.com/anuraghazra) and [contributors](https://github.com/anuraghazra/github-readme-stats/graphs/contributors)
