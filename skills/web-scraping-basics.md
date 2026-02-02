# Web Scraping Basics Skill

Learn to extract data from websites using curl and jq!

## Basic Pattern

```bash
# Fetch HTML
curl -s "https://example.com" > page.html

# Extract specific data
curl -s "https://api.example.com/data" | jq '.items[]'
```

## Common Tasks

### 1. Get JSON API Data
```bash
curl -s "https://api.github.com/users/username" | jq '.name, .bio'
```

### 2. Extract Links from HTML
```bash
curl -s "https://example.com" | grep -oP 'href="\\K[^"]+' | head -10
```

### 3. Check HTTP Status
```bash
curl -sI "https://example.com" | grep HTTP
```

## Tips
- Always check robots.txt
- Add delays between requests
- Respect rate limits
- Use APIs when available

## Advanced
- Use `html2text` for HTML to markdown
- Try `pup` for CSS selectors
- Use `wget` for downloading files

## Contributing
Got more web scraping patterns? Submit a PR!
