The CICD would separate few parts: `lint, test, staging, and production`。

## Testing
Example: `test.yml`
```
name: CI
on:
  push:
    branches: [ '**/*', '!main' ]
jobs:
  lint:
    name: Lint & Type Check
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v2
      - uses: actions/cache@v2
        id: node_modules-cache
        with:
          path: '**/node_modules'
          key: ${{ runner.os }}-node_modules-${{ hashFiles('**/yarn.lock') }}
          restore-keys: |
            ${{ runner.os }}-node_modules-
      - name: Install Dependencies
        if: steps.node_modules-cache.outputs.cache-hit != 'true'
        run: yarn install --prefer-offline
      # TODO: Enable junit xml report later with `yarn lint -f junit -o reports/junit/eslint/results.xml`
      # Because GitHub Workflow doesn't support junit reports yet.
      - name: Run ESLint
        run: yarn lint --color
      - name: Run Typescript Type-Check
        run: yarn type-check
```

## Staging
Example: `staging.yml` for AWS
```
name: CD Staging

on:
  push:
    branches:
      - main
      - '**force_deploy**'

env:
  AWS_ENVIRONMENT_NAME: 'HWHL'
  API_BASE_URL: https://api-dev.hwhl.com/
  WEB_BASE_URL: https://staging.hwhl.com/

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - uses: actions/checkout@v2

      - uses: actions/cache@v2
        id: node_modules-cache
        with:
          path: '**/node_modules'
          key: ${{ runner.os }}-node_modules-${{ hashFiles('**/yarn.lock') }}
          restore-keys: |
            ${{ runner.os }}-node_modules-
      - name: Install Dependencies
        if: steps.node_modules-cache.outputs.cache-hit != 'true'
        run: yarn install --prefer-offline

      # TODO: Enable junit xml report later with `yarn lint -f junit -o reports/junit/eslint/results.xml`
      # Because GitHub Workflow doesn't support junit reports yet.
      - name: Run ESLint
        run: yarn lint --color

  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: [ lint ]

    steps:
      - uses: actions/checkout@v2

      - uses: actions/setup-node@v1
        with:
          node-version: '14.x'
          registry-url: 'https://registry.npmjs.org'

      - name: Install
        run: |
          node -v
          yarn -v
          yarn --ignore-engines
      - name: Build
        run: yarn build

      - name: PostBuild
        run: yarn postbuild

      - name: Deploy
        uses: hmanzur/actions-aws-eb@v1.0.0
        with:
          command: 'deploy ${{ env.AWS_ENVIRONMENT_NAME }}'
        env:
          API_BASE_URL: ${{ env.API_BASE_URL }}
```