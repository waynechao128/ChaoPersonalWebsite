# Chao Wang, Ph.D. - Personal Academic Website

This is the source code for my personal academic website, built with Jekyll using the Academic Pages template.

## About

This website showcases my research in ecohydrology, remote sensing, and environmental science. It includes:

- Publications from peer-reviewed journals
- Research project descriptions
- Datasets and resources
- CV and contact information

## Website URL

The website is hosted at: https://waynechao128.github.io/ChaoPersonalWebsite/

## Local Development

### Prerequisites

To run this website locally, you need:

1. **Ruby** (version 2.5.0 or higher)
2. **Bundler** gem
3. **Jekyll** and dependencies (installed via Bundler)

### Installation

#### On Linux/WSL:

```bash
# Install Ruby and dependencies
sudo apt install ruby-dev ruby-bundler nodejs build-essential gcc make

# Install gem dependencies
bundle install

# Serve the website locally
bundle exec jekyll serve -l -H localhost
```

#### On macOS:

```bash
# Install Ruby (if not already installed)
brew install ruby
brew install node

# Install Bundler
gem install bundler

# Install gem dependencies
bundle install

# Serve the website locally
bundle exec jekyll serve -l -H localhost
```

### Viewing Locally

After running `bundle exec jekyll serve`, the website will be available at:
```
http://localhost:4000/ChaoPersonalWebsite/
```

The local server will automatically rebuild and refresh when you make changes to files.

## Site Structure

```
.
├── _config.yml           # Site configuration
├── _data/                # Data files (navigation, UI text)
├── _includes/            # HTML includes (headers, footers, etc.)
├── _layouts/             # Page layouts
├── _pages/               # Main site pages (about, CV, etc.)
├── _portfolio/           # Research project descriptions
├── _publications/        # Individual publication entries
├── _sass/                # SASS stylesheets
├── assets/               # CSS, JS, and other assets
├── files/                # PDFs and downloadable files
├── images/               # Image files
└── Gemfile               # Ruby gem dependencies
```

## Adding Content

### Adding a Publication

Create a new markdown file in `_publications/` with the following format:

```markdown
---
title: "Your Paper Title"
collection: publications
category: journals
permalink: /publication/2024-your-paper
date: 2024-01-01
venue: 'Journal Name'
paperurl: 'https://doi.org/...'
citation: 'Author list (2024). Title. <i>Journal</i>, volume, pages.'
---

Brief description of the paper.
```

### Adding a Research Project

Create a new markdown file in `_portfolio/`:

```markdown
---
title: "Project Title"
excerpt: "Brief project description"
collection: portfolio
date: 2024-01-01
---

## Overview
Project details here...
```

### Updating Your Information

Edit `_config.yml` to update:
- Personal information (name, bio, location)
- Social media links
- Google Scholar, ORCID, ResearchGate profiles
- Email address

### Modifying Pages

Main pages are in `_pages/`:
- `about.md` - Home page
- `publications.md` - Publications list
- `portfolio.html` - Research projects
- `cv.md` - Curriculum vitae
- `datasets.md` - Available datasets

## Deployment

### GitHub Pages

This site is configured to deploy automatically via GitHub Pages:

1. Push changes to the repository
2. GitHub Pages will automatically build and deploy
3. Changes will be live at the configured URL

### Manual Deployment

To build the site manually:

```bash
bundle exec jekyll build
```

The generated site will be in the `_site/` directory.

## Credits

This website is based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, which is a fork of the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme

## Contact

**Chao Wang, Ph.D.**
- Email: chao.wang@upr.edu, waynechao128@gmail.com
- Institution: University of North Carolina at Chapel Hill
- Department: Earth, Marine, and Environmental Sciences

## License

© 2025 Chao Wang. All rights reserved.
