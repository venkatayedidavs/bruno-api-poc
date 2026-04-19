## Bruno API POC

API test collections managed with [Bruno](https://www.usebruno.com/), with CI/CD via GitHub Actions.

## Structure

```
├── Swagger Petstore - OpenAPI 3.0/   # Collection tracked in Git
│   ├── environments/                  # Environment configs
│   ├── pet/                           # Pet API requests
│   ├── store/                         # Store API requests
│   ├── user/                          # User API requests
│   └── opencollection.yml             # Bruno collection config
├── .github/workflows/                 # CI/CD pipeline
├── package.json                       # Bruno CLI dependency
└── README.md
```

## Local Setup

### Opening these collections in Bruno

1. Open Bruno desktop app
2. Click **Open Collection**
3. Navigate to this repo's folder and select the collection folder
4. Bruno will now show the collection alongside your local-only collections

### Running tests locally

```bash
npm install
npm run test:petstore
```

### Adding more collections to Git

1. Copy the collection folder from your local Bruno directory into this repo
2. Open the copied version in Bruno (from this repo's path)
3. Commit and push

### Keeping collections local-only

Simply keep them in your original Bruno folder
(`~/Library/CloudStorage/OneDrive-IKEA/Documents/bruno/`).
Do not copy them into this repo.

## CI/CD

GitHub Actions runs the Bruno CLI on every push to `main` and on pull requests.
See [.github/workflows/bruno-tests.yml](.github/workflows/bruno-tests.yml).

Test results are uploaded as artifacts in HTML format.
