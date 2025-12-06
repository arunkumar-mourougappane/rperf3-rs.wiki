# GitHub Wiki Documentation - Upload Instructions

The wiki documentation has been created in the `/wiki` directory. To publish to GitHub:

## Automated Upload (Recommended)

GitHub wikis are Git repositories. Clone and push:

```bash
# From the rperf3-rs directory
cd ..

# Clone the wiki repository
git clone https://github.com/YOUR_USERNAME/rperf3-rs.wiki.git

# Copy wiki files
cp -r rperf3-rs/wiki/* rperf3-rs.wiki/

# Commit and push
cd rperf3-rs.wiki
git add .
git commit -m "Add comprehensive wiki documentation"
git push origin master
```

## Manual Upload

If you prefer to create pages through GitHub's web interface:

1. Go to your repository: `https://github.com/YOUR_USERNAME/rperf3-rs`
2. Click the "Wiki" tab
3. Click "Create the first page" or "New Page"
4. For each file in `/wiki`, create a corresponding wiki page:
   - Copy the content from the markdown file
   - Use the filename without `.md` as the page title
   - Save the page

## Wiki Pages Created

The following pages have been created in `/home/amouroug/rperf3-rs/wiki/`:

1. **Home.md** - Wiki homepage with overview and quick links
2. **Getting-Started.md** - Installation and first test guide
3. **Command-Reference.md** - Complete CLI option documentation
4. **Usage-Examples.md** - Common scenarios and use cases
5. **Understanding-Output.md** - Interpreting test results and metrics
6. **Library-API.md** - Using rperf3-rs as a Rust library
7. **Performance-Tips.md** - Optimization and tuning guide
8. **Troubleshooting.md** - Common issues and solutions
9. **FAQ.md** - Frequently asked questions

## Page Order

For best navigation, create pages in this order:

1. Home
2. Getting Started
3. Command Reference
4. Usage Examples
5. Understanding Output
6. Performance Tips
7. Library API
8. Troubleshooting
9. FAQ

## Verification

After uploading, verify:

- All internal links work (e.g., `[Getting Started](Getting-Started)`)
- Markdown renders correctly
- Code blocks have proper syntax highlighting
- Tables display properly

## Customization

You can customize:

- Replace `YOUR_USERNAME` with your actual GitHub username
- Add screenshots to illustrate output examples
- Add diagrams for network topology examples
- Link to issues/discussions from relevant sections

## Notes

- GitHub wiki pages use kebab-case URLs (e.g., `Getting-Started`)
- Internal links use the same format: `[text](Page-Name)`
- The wiki repository is separate from the main repository
- Anyone with write access can edit the wiki (by default)

## Quick Reference Card

Consider creating an additional quick reference page:

```markdown
# Quick Reference

## Essential Commands

Server: `rperf3 -s`
Client: `rperf3 -c <host>`
UDP: `rperf3 -c <host> -u -b 100M`
Reverse: `rperf3 -c <host> -R`
JSON: `rperf3 -c <host> -J`

## Common Options

- `-p <port>` - Custom port
- `-t <sec>` - Test duration
- `-i <sec>` - Interval reporting
- `-P <num>` - Parallel streams

## Bandwidth Notation

- `K` = Kbits/sec (1,000)
- `M` = Mbits/sec (1,000,000)
- `G` = Gbits/sec (1,000,000,000)
```

This can be helpful for users who need quick command reminders.
