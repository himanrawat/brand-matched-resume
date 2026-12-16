# brand-matched-resume

Extract a company's design system from their website, then generate a CV and cover letter styled to match their brand.

## Layout

```
brand-matched-resume/
├── tools/
│   └── extract-design-system/     # CLI that pulls design tokens from a URL (upstream clone)
└── companies/
    └── <company>/
        ├── design-system/
        │   ├── tokens.css         # CSS custom properties
        │   ├── tokens.json        # same tokens as JSON
        │   └── raw/               # extractor output (raw.json, normalized.json)
        └── application/
            ├── cv/                # main CV: HTML source, PDFs, notes
            ├── cover-letter/      # main cover letter: HTML source, PDFs, notes
            ├── variants/          # alternative CV / letter layouts
            ├── application-form-answers.md
            └── <company>-application.html
```

## New company

1. Build the extractor once:
   ```sh
   cd tools/extract-design-system
   npm install && npx playwright install chromium && npm run build
   ```
2. Run it from a new company folder (it writes into the current directory):
   ```sh
   mkdir -p companies/<company> && cd companies/<company>
   node ../../tools/extract-design-system/dist/cli.js --help   # check the exact flags
   ```
   It creates `design-system/tokens.{json,css}` and `.extract-design-system/{raw,normalized}.json`. Move the last two into `design-system/raw/`.
3. Copy a CV or cover letter from `companies/jumbo/application/` as a starting point and restyle it with the new tokens.

## Companies

| Company | Source page | Role |
|---|---|---|
| Jumbo | https://nl.jobs.jumbo.com/vestiging/jumbo-kantoor-veghel/ | Frontend Engineer |
