# Weekly Dev Chat Website

A static website for the Weekly Dev Chat community - a weekly virtual developer chat that meets every Tuesday at 12pm Alberta Time.

**Live Site**: [weeklydevchat.com](https://weeklydevchat.com)

![GitHub Pages](https://github.com/weeklydevchat/weeklydevchat.github.io/actions/workflows/ci.yml/badge.svg)
[![Built with Material for MkDocs](https://img.shields.io/badge/Material_for_MkDocs-526CFE?style=for-the-badge&logo=MaterialForMkDocs&logoColor=white)](https://squidfunk.github.io/mkdocs-material/)

## About

This is a static site built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and hosted on GitHub Pages. The site features:
- Weekly blog posts for Tuesday chat topics
- Tag-based browsing to filter posts by topic
- Host information and community guidelines
- Sponsor information
- Automatic deployment via GitHub Actions

## Technology Stack

- **Static Site Generator**: [MkDocs](https://www.mkdocs.org)
- **Theme**: [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- **Language**: Python 3.x
- **Hosting**: GitHub Pages
- **CI/CD**: GitHub Actions
- **Container Support**: Docker Compose

## Quick Start

### Prerequisites

- Python 3.x (recommended: use a virtual environment)
- OR Docker and Docker Compose

### Local Development (Native)

1. Install dependencies:
   ```bash
   uv sync
   ```

2. Start the development server:
   ```bash
   uv run mkdocs serve       
   ```

3. Open your browser to [http://127.0.0.1:8000](http://127.0.0.1:8000)


4. Run the image scripts if required: 
   ```bash
   uv run python scripts/optimize_image.py foo.png
   uv run scripts/optimize_all_images.sh 
   ```

### Local Development (Docker)

1. Start the development server:
   ```bash
   docker compose up app
   ```

2. Open your browser to [http://localhost:8000](http://localhost:8000)

**Hot Reloading**: The Docker development environment supports hot reloading out of the box. When you edit any file in the `docs/` directory (or `mkdocs.yml`), the site will automatically rebuild and your browser will refresh to show the changes.

**Pip Cache**: Python packages are cached in a Docker volume (`pip-cache`), so subsequent container starts are faster since packages don't need to be re-downloaded.

To stop the server, press `Ctrl+C`. To completely remove containers and volumes:
```bash
docker compose down -v
```

## Creating Blog Posts

### Using Helper Scripts

We provide scripts to automatically create properly formatted blog posts for the next Tuesday:

**Bash (Linux/macOS)**:
```bash
./create_post.sh
```

**PowerShell (Windows)**:
```powershell
.\create_post.ps1
```

These scripts will:
- Calculate the date of the next Tuesday (or use today if it's Tuesday)
- Create the directory structure: `docs/posts/YYYY/MM/DD/`
- Generate an `index.md` file with proper frontmatter

### Manual Blog Post Creation

1. Create a directory following the date pattern: `docs/posts/YYYY/MM/DD/`

2. Create an `index.md` file with the following frontmatter:
   ```yaml
   ---
   title: "Your Blog Post Title"
   date: YYYY-MM-DD
   authors:
     - chris
   categories:
     # use existing categories when possible, in YAML list format.
     - CATEGORY_ONE
     - CATEGORY_TWO
   tags:
     # use existing tags when possible, in YAML list format.
     - TAG_ONE
     - TAG_TWO
   ---
   ```

3. Add your content following this template:
   ```markdown
   TOPIC_INTRODUCTION_HERE

   Everyone is welcome to [join](https://weeklydevchat.com/join/) as long as you are kind, supportive, and respectful of others. Proton Meet link will be posted at 12pm ABT (CST).

   ![alt text](YYYY-MM-DD_image_filename.webp)
   ```

4. Add any images to the same directory as the post

5. **Optimize images** for the web before committing (see [Optimizing Images](#optimizing-images) below)

### Optimizing Images

After adding an image to a post, run the optimization script to convert it to WebP and resize it for the web:

```bash
uv run python scripts/optimize_image.py docs/posts/YYYY/MM/DD/your_image.png
```

This will create an optimized `.webp` file alongside the original. Update your post's markdown to reference the new `.webp` file, then delete the original if no longer needed.

**Options:**

| Flag | Default | Description |
|------|---------|-------------|
| `--quality` | 80 | WebP quality (1–100) |
| `--max-width` | 1200 | Max width in pixels (won't upscale) |

**Examples:**

```bash
# Optimize a single image with defaults
uv run python scripts/optimize_image.py docs/posts/2026/04/14/photo.png

# Batch optimize multiple images
uv run python scripts/optimize_image.py docs/posts/2026/04/14/*.png docs/posts/2026/04/14/*.jpg

# Custom quality and max width
uv run python scripts/optimize_image.py --quality 90 --max-width 1600 image.jpeg
```



### Categories and Tags

Categories are broad topic groupings and tags are specific topic labels for filtering. **Please use existing categories and tags when possible** to keep the taxonomy consistent. New ones can be added when truly needed.

To see all categories and tags currently in use, run:

**Bash (Linux/macOS)**:
```bash
uv run python scripts/find_tags_categories.py
```

**PowerShell (Windows)**:
```powershell
uv run python scripts/find_tags_categories.py
```

This script requires `pyyaml`, which is included in the dev dependencies. It is also run automatically by the `create_post` scripts when scaffolding a new post.

## Updating Sponsors

Sponsor and donor entries live in [`data/sponsors.yml`](data/sponsors.yml), which is loaded into the sponsors page via the [`mkdocs-macros`](https://mkdocs-macros-plugin.readthedocs.io/) plugin. The file's header comment documents the schema, consent policy, and how to reference one sponsor across multiple years. Sponsor IDs (`sponsor-NNNNN`) are assigned by the maintainer from a private sponsor list, so ask for one rather than picking your own. Name each logo after its sponsor's ID, place it in `docs/assets/sponsors/`, and reference the filename via the `image:` field (e.g. `image: sponsor-00001.webp` → `docs/assets/sponsors/sponsor-00001.webp`). Optimize logos with `python3 scripts/optimize_image.py` before committing.

## Project Structure

```
.
├── mkdocs.yml                 # Main configuration file
├── pyproject.toml             # Python dependencies + uv config
├── uv.lock                    # Locked dependency tree
├── docker-compose.yml         # Docker development environment
├── create_post.sh             # Bash script to create blog posts
├── create_post.ps1            # PowerShell script to create blog posts
├── scripts/
│   ├── find_tags_categories.py # List all existing tags and categories
│   └── optimize_image.py       # Optimize images for the web (PNG/JPEG → WebP)
├── data/
│   └── sponsors.yml           # Sponsor & donor data (consumed by macros plugin)
├── .github/
│   ├── dependabot.yml         # Dependabot configuration
│   └── workflows/
│       └── ci.yml             # GitHub Actions deployment
└── docs/                      # All site content
    ├── .authors.yml           # Author metadata
    ├── index.md               # Homepage
    ├── join.md                # How to join
    ├── tags.md                # Tags index page (auto-populated by tags plugin)
    ├── hosts/                 # Current hosts
    ├── past-hosts/            # Past hosts
    ├── sponsors/              # Sponsors page (index.md)
    ├── posts/                 # Blog posts (YYYY/MM/DD/)
    ├── assets/                # Images, logos
    │   └── sponsors/          # Sponsor logos (referenced by data/sponsors.yml)
    └── stylesheets/
        ├── extra.css          # Site-wide custom CSS
        └── sponsors.css       # Sponsors page styling
```

## Common Commands

```bash
# Development
mkdocs serve                    # Start development server
mkdocs serve -a 0.0.0.0:8000   # Start server accessible on network

# Build
mkdocs build                    # Build static site to site/ directory
mkdocs build --clean            # Clean build

# Optimize an image for the web
uv run python scripts/optimize_image.py docs/posts/YYYY/MM/DD/image.png

# Help
mkdocs -h                       # Show help

# Docker
docker compose up app           # Start development server (with hot reloading)
docker compose down             # Stop containers
docker compose down -v          # Stop containers and remove volumes (uv cache)
```

## Deployment

### Automatic Deployment

Pushes to the `main` branch automatically trigger deployment via GitHub Actions:

1. The workflow builds the site using `mkdocs gh-deploy`
2. The static HTML is pushed to the `gh-pages` branch
3. GitHub Pages serves the site from `gh-pages`

See [.github/workflows/ci.yml](.github/workflows/ci.yml) for details.

### Manual Deployment

While not typically needed, you can manually deploy:
```bash
mkdocs gh-deploy --force
```

## Dependency Management

The project uses **Dependabot** to automatically keep dependencies up to date. Dependabot is configured to check weekly for:
- Python package updates (mkdocs-material)
- GitHub Actions updates

When updates are available, Dependabot creates pull requests automatically. Review and merge these PRs after verifying the CI workflow passes.

## Troubleshooting

### Build Fails
- Check YAML syntax in post frontmatter
- Verify all referenced images exist
- Check `mkdocs.yml` for syntax errors
- Review GitHub Actions logs for deployment failures

### Images Not Loading
- Image paths must be relative to the markdown file (e.g., `![alt](image.webp)`)
- Verify the image file exists in the same directory as the post's `index.md`

### Navigation Issues
- File paths in the `nav:` section of `mkdocs.yml` must match actual file locations
- New pages need to be added to `nav:` manually

### Styling Not Applied
- Check `docs/stylesheets/extra.css` for syntax errors
- Clear your browser cache
- Theme updates may rename CSS classes — check the [Material for MkDocs changelog](https://squidfunk.github.io/mkdocs-material/changelog/)

## Resources

- [MkDocs Documentation](https://www.mkdocs.org)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [Material Blog Plugin](https://squidfunk.github.io/mkdocs-material/plugins/blog/)
- [Material Tags Plugin](https://squidfunk.github.io/mkdocs-material/plugins/tags/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

## Community

Join our virtual chat every Tuesday at 12pm Alberta Time! Visit [weeklydevchat.com/join](https://weeklydevchat.com/join) for details.  We also occasionally do in real-life events.
