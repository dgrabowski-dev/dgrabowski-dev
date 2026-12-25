# Getting secrets out of a legacy .NET Framework app

*Connection strings, API keys and passwords committed in `Web.config`: how to get them out of source control without a rewrite, and without breaking deployments.*

## Where they hide

Before changing anything, find them all. In a legacy ASP.NET app they are usually in:

- `Web.config`: `<connectionStrings>`, `<appSettings>`, `<system.net><mailSettings>`, machine keys.
- `Web.Release.config` and other transforms, which are easy to miss.
- Constants in code: `const string ApiKey = "..."`.
- Publish profiles, deployment scripts, SSIS packages, scheduled-task arguments.
- **Git history.** Removing a secret from the latest commit does not remove it from the repository.

A search for `password=`, `pwd=`, `key=`, `secret`, `token` and long base64 strings across the repository, including history (`git log -p -S "password="`), gives the list.

## Step 1: move them out of the committed file

.NET Framework config supports `configSource` and `file`, which load a section from another file:

```xml
<!-- Web.config: committed -->
<connectionStrings configSource="connectionStrings.config" />
<appSettings file="secrets.config">
  <add key="FeatureX" value="true" />   <!-- non-secret settings stay here -->
</appSettings>
```

`connectionStrings.config` is git-ignored, and a `connectionStrings.example.config` with placeholders is committed so a new developer knows what to create. No code changes, no new libraries. The migration repo's legacy app is set up this way.

## Step 2: protect them on the server

The file on the server is still plain text. Options, in increasing order of effort:

- **Restrict the file's ACL** to the app pool identity and administrators.
- **Encrypt the section** with `aspnet_regiis -pef connectionStrings <path>`. It is decrypted transparently at runtime with the machine's DPAPI key, so it is unreadable when copied elsewhere.
- **Windows authentication to SQL Server** (`Integrated Security=true` with the app pool identity as the login), which removes the database password altogether. Often the best fix.
- **A secret store** (Azure Key Vault, AWS Secrets Manager) through a configuration builder (`Microsoft.Configuration.ConfigurationBuilders`), for keys that rotate.

## Step 3: rotate

Every secret that was ever committed must be treated as **leaked**: anyone with a clone of the repository has it. Rotate each one: a new database password, a new API key, a new SMTP password. Removing it from history (`git filter-repo`) is worth doing but does not replace rotation, because clones and backups already exist.

Rotate one at a time, with the deployment for each prepared, so a mistake affects one integration and is easy to undo.

## Step 4: keep it from coming back

- A secret scanner in CI (GitHub secret scanning, `gitleaks`) that fails the build.
- In new .NET code: user secrets for development, environment variables or a secret store in production, and nothing secret in `appsettings.json`.
- The `.example` file pattern, so "how do I run this?" never gets the answer "copy my config".

## What I took from it

Most of the work is finding the secrets and rotating them; the configuration change itself is small. Do it in that order: inventory, move, protect, rotate, prevent.
