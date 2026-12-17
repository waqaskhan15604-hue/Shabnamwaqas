# Shabnamwaqas
name: Build Android APK from uploaded source ZIP  on:   workflow_dispatch:   push:     paths:       - 'Arbitrage_Paper_Scanner_Android_Source.zip'       - '.github/workflows/build.yml'  permissions:   contents: read  jobs:   build:     runs-on: ubuntu-latest      steps:       - uses: actions/checkout@v4          if-no-files-found: error
