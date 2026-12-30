name: Billy Maven scope lab

on:
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read

jobs:
  scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Install Billy
        working-directory: ${{ runner.temp }}
        run: |
          curl -fsSL https://download.codesec.aquasec.com/billy/install.sh -o install.sh
          curl -fsSL https://github.com/argonsecurity/releases/releases/latest/download/install.sh.checksum -o install.sh.checksum
          sha256sum --check install.sh.checksum
          BINDIR="." sh install.sh
          ./billy --version || true

      - name: Test Billy before and after the Maven build
        env:
          BILLY_SERVER: https://billy.asia-1.codesec.aquasec.com
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          AQUA_KEY: ${{ secrets.AQUA_KEY }}
          AQUA_SECRET: ${{ secrets.AQUA_SECRET }}
        run: |
          run_billy() {
            "$RUNNER_TEMP/billy" generate \
              --access-token "$GITHUB_TOKEN" \
              --aqua-key "$AQUA_KEY" \
              --aqua-secret "$AQUA_SECRET" \
              --cspm-url https://asia-1.api.cloudsploit.com \
              --artifact-path "$1"
          }

          echo "=== Scan A: Project root before Maven build ==="
          run_billy "$GITHUB_WORKSPACE"

          echo "=== Build WAR and list Maven dependencies ==="
          mvn -B clean verify
          mvn -B dependency:tree

          WAR="$GITHUB_WORKSPACE/target/maven-scope-lab-1.0.0.war"
          echo "=== Libraries packaged in the WAR ==="
          unzip -Z1 "$WAR" | awk '/^WEB-INF\/lib\/.*\.jar$/'

          echo "=== Scan B: Project root after Maven build ==="
          run_billy "$GITHUB_WORKSPACE" --strict

          echo "=== Scan C: Standalone WAR input test ==="
          run_billy "$WAR"
        #  run_billy "$GITHUB_WORKSPACE" --strict
