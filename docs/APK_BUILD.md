# CashFlowDigital APK build

The workflow in `.github/workflows/build-cashflowdigital-apk.yml` packages the hosted Progressive Web App at `https://cashflowdigital.vercel.app` as an Android Trusted Web Activity using Bubblewrap.

Run **Build CashFlowDigital APK** from the repository's GitHub Actions tab, or push a change to the workflow on `main`. When the run finishes, download the `cashflowdigital-apk` artifact from the workflow summary.

This workflow creates an ephemeral signing key for a downloadable test APK. That APK is suitable for testing and direct installation, but it is not the permanent upload key for a Google Play release. For Play Store distribution, replace the ephemeral key step with a protected repository secret containing the release keystore and use a stable signing key that the project owner controls and backs up.

The hosted URL must continue serving the PWA manifest at `https://cashflowdigital.vercel.app/manifest.webmanifest`. For the Trusted Web Activity to open without browser chrome, the production site should also publish the Digital Asset Links file at `https://cashflowdigital.vercel.app/.well-known/assetlinks.json` using the final release certificate fingerprint.
