<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>NimoteShot Wiki</span></h1><p><strong><span>Create professional App Store &amp; Google Play screenshots from real app captures.</span></strong></p><p><span>Welcome to the official documentation for </span><a href="https://github.com/mobiledevloperlab/nimoteshot"><span>NimoteShot</span></a><span>, a free, open-source screenshot generator for developers publishing apps on iOS and Android.</span></p><p><span>NimoteShot combines AI-assisted content generation with a local, editable rendering workflow. Turn real application screenshots into polished, localized store assets without rebuilding layouts for every release.</span></p><h2><span>✨ Key Features</span></h2><ul><li><p><strong><span>AI-Assisted Screenshot Design</span></strong><span> — Analyze real app screenshots and generate suggested headlines, subtitles, and design directions.</span></p></li><li><p><strong><span>Visual Editor</span></strong><span> — Customize text, colors, layouts, and templates directly in your browser.</span></p></li><li><p><strong><span>Multi-Device Export</span></strong><span> — Generate screenshots for supported iPhone, iPad, and Android device resolutions.</span></p></li><li><p><strong><span>17 Languages</span></strong><span> — Create localized screenshots with individually editable translations.</span></p></li><li><p><strong><span>Manual Mode</span></strong><span> — Design and export screenshots without an AI provider or API key.</span></p></li><li><p><strong><span>Local Rendering</span></strong><span> — Render and export assets locally without relying on cloud image generation.</span></p></li><li><p><strong><span>CLI Automation</span></strong><span> — Integrate screenshot generation into repeatable release workflows.</span></p></li></ul><h2><span>🚀 Quick Start</span></h2><h3><span>1. Clone the repository</span></h3><pre><code><span>git clone https://github.com/mobiledevloperlab/nimoteshot.git
cd nimoteshot</span></code></pre><h3><span>2. Install and launch</span></h3><p><strong><span>macOS / Linux</span></strong></p><pre><code><span>./install.sh</span></code></pre><p><strong><span>Windows (PowerShell)</span></strong></p><pre><code><span>powershell -ExecutionPolicy Bypass -File .\install.ps1</span></code></pre><p><span>Requires Python 3.11 or newer.</span></p><h3><span>3. Open the Web Studio</span></h3><p><span>By default, visit:</span></p><p><code><span>http://127.0.0.1:8765</span></code></p><p><span>If the installer selects a different port, use the URL displayed in the terminal.</span></p><h3><span>4. Generate your screenshots</span></h3><ol start="1"><li><p><span>Enter your app name and description.</span></p></li><li><p><span>Upload your original screenshots.</span></p></li><li><p><span>Select target devices and languages.</span></p></li><li><p><span>Choose AI-assisted or manual design.</span></p></li><li><p><span>Review and customize your previews.</span></p></li><li><p><span>Export your finished PNGs or ZIP package.</span></p></li></ol><h2><span>🖼️ Example Output</span></h2><p><span>The following examples were created using real screenshots from </span><a href="https://nimotecode.com/"><span>NimoteCode</span></a><span>, a mobile IDE for Android and iOS.</span></p><p><span>&lt;p align="center"&gt;<br>  &lt;img src="</span><a href="https://raw.githubusercontent.com/mobiledevloperlab/nimoteshot/master/demo/nimotecode/originals/code-editor.png"><span>https://raw.githubusercontent.com/mobiledevloperlab/nimoteshot/master/demo/nimotecode/originals/code-editor.png</span></a><span>" alt="Original NimoteCode screenshot" width="230"/&gt;<br>  &amp;nbsp;&amp;nbsp;&amp;nbsp;&amp;nbsp;<br>  &lt;img src="</span><a href="https://raw.githubusercontent.com/mobiledevloperlab/nimoteshot/master/demo/nimotecode/previews/01_feature.png"><span>https://raw.githubusercontent.com/mobiledevloperlab/nimoteshot/master/demo/nimotecode/previews/01_feature.png</span></a><span>" alt="Generated NimoteCode store screenshot" width="230"/&gt;<br>&lt;/p&gt;</span></p><p><span>&lt;p align="center"&gt;<br>  &lt;sub&gt;Original app screenshot → Generated store screenshot&lt;/sub&gt;<br>&lt;/p&gt;</span></p><p><span>AI helps understand the product and draft marketing content. The final images are rendered using editable templates, preserving the original app interface.</span></p><h2><span>📚 Documentation</span></h2>
Guide | Description
-- | --
Project Overview | Features, project structure, and repository information
Installation | Setup instructions and dependencies
Demo & Examples | Sample screenshots and generated assets
Issues & Feedback | Report bugs, suggest improvements, and request features
Contributing | Explore contributions and pull requests

<h2><span>🔒 Privacy &amp; AI</span></h2><p><span>NimoteShot renders and exports images locally.</span></p><p><span>When AI assistance is enabled, selected screenshots and product context may be sent to your configured model provider for analysis.</span></p><p><span>For an offline workflow, use manual design mode. A compatible locally hosted AI model can also avoid sending screenshot analysis to a cloud provider.</span></p><h2><span>🤝 Open Source &amp; Community</span></h2><p><span>NimoteShot is free and open source under the </span><strong><span>AGPL-3.0-or-later</span></strong><span> license.</span></p><p><span>Contributions, bug reports, feature suggestions, and feedback are welcome.</span></p><p><a href="https://github.com/mobiledevloperlab/nimoteshot"><strong><span>GitHub Repository</span></strong></a><span> · </span><a href="https://github.com/mobiledevloperlab/nimoteshot/issues"><strong><span>Report an Issue</span></strong></a><span> · </span><a href="https://github.com/mobiledevloperlab/nimoteshot/discussions"><strong><span>Discussions</span></strong></a></p><div><hr></div><p><span>*Built by the developer of </span><a href="https://nimotecode.com/"><span>NimoteCode</span></a><span> to make app store screenshot preparation less repetitive</span></p></body></html><!--EndFragment-->
</body>
</html># NimoteShot Wiki

**Create professional App Store & Google Play screenshots from real app captures.**

Welcome to the official documentation for [[NimoteShot](https://github.com/mobiledevloperlab/nimoteshot)](https://github.com/mobiledevloperlab/nimoteshot), a free, open-source screenshot generator for developers publishing apps on iOS and Android.

NimoteShot combines AI-assisted content generation with a local, editable rendering workflow. Turn real application screenshots into polished, localized store assets without rebuilding layouts for every release.

## ✨ Key Features

- **AI-Assisted Screenshot Design** — Analyze real app screenshots and generate suggested headlines, subtitles, and design directions.
- **Visual Editor** — Customize text, colors, layouts, and templates directly in your browser.
- **Multi-Device Export** — Generate screenshots for supported iPhone, iPad, and Android device resolutions.
- **17 Languages** — Create localized screenshots with individually editable translations.
- **Manual Mode** — Design and export screenshots without an AI provider or API key.
- **Local Rendering** — Render and export assets locally without relying on cloud image generation.
- **CLI Automation** — Integrate screenshot generation into repeatable release workflows.

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/mobiledevloperlab/nimoteshot.git
cd nimoteshot
```

### 2. Install and launch

**macOS / Linux**

```bash
./install.sh
```

**Windows (PowerShell)**

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Requires Python 3.11 or newer.

### 3. Open the Web Studio

By default, visit:

`http://127.0.0.1:8765`

If the installer selects a different port, use the URL displayed in the terminal.

### 4. Generate your screenshots

1. Enter your app name and description.
2. Upload your original screenshots.
3. Select target devices and languages.
4. Choose AI-assisted or manual design.
5. Review and customize your previews.
6. Export your finished PNGs or ZIP package.

## 🖼️ Example Output

The following examples were created using real screenshots from [[NimoteCode](https://nimotecode.com/)](https://nimotecode.com), a mobile IDE for Android and iOS.

<p align="center">
  <img src="https://raw.githubusercontent.com/mobiledevloperlab/nimoteshot/master/demo/nimotecode/originals/code-editor.png" alt="Original NimoteCode screenshot" width="230"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/mobiledevloperlab/nimoteshot/master/demo/nimotecode/previews/01_feature.png" alt="Generated NimoteCode store screenshot" width="230"/>
</p>

<p align="center">
  <sub>Original app screenshot → Generated store screenshot</sub>
</p>

AI helps understand the product and draft marketing content. The final images are rendered using editable templates, preserving the original app interface.

## 📚 Documentation

| Guide | Description |
|---|---|
| [[Project Overview](https://github.com/mobiledevloperlab/nimoteshot)](https://github.com/mobiledevloperlab/nimoteshot) | Features, project structure, and repository information |
| [[Installation](https://github.com/mobiledevloperlab/nimoteshot#installation)](https://github.com/mobiledevloperlab/nimoteshot#installation) | Setup instructions and dependencies |
| [[Demo & Examples](https://github.com/mobiledevloperlab/nimoteshot/tree/master/demo)](https://github.com/mobiledevloperlab/nimoteshot/tree/master/demo) | Sample screenshots and generated assets |
| [[Issues & Feedback](https://github.com/mobiledevloperlab/nimoteshot/issues)](https://github.com/mobiledevloperlab/nimoteshot/issues) | Report bugs, suggest improvements, and request features |
| [[Contributing](https://github.com/mobiledevloperlab/nimoteshot/pulls)](https://github.com/mobiledevloperlab/nimoteshot/pulls) | Explore contributions and pull requests |

## 🔒 Privacy & AI

NimoteShot renders and exports images locally.

When AI assistance is enabled, selected screenshots and product context may be sent to your configured model provider for analysis.

For an offline workflow, use manual design mode. A compatible locally hosted AI model can also avoid sending screenshot analysis to a cloud provider.

## 🤝 Open Source & Community

NimoteShot is free and open source under the **AGPL-3.0-or-later** license.

Contributions, bug reports, feature suggestions, and feedback are welcome.

**[[GitHub Repository](https://github.com/mobiledevloperlab/nimoteshot)](https://github.com/mobiledevloperlab/nimoteshot)** · **[[Report an Issue](https://github.com/mobiledevloperlab/nimoteshot/issues)](https://github.com/mobiledevloperlab/nimoteshot/issues)** · **[[Discussions](https://github.com/mobiledevloperlab/nimoteshot/discussions)](https://github.com/mobiledevloperlab/nimoteshot/discussions)**

---

*Built by the developer of [[NimoteCode](https://nimotecode.com/)](https://nimotecode.com) to make app store screenshot preparation less repetitive.*