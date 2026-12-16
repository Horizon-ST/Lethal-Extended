## Contributing

Contributions should keep the pack maintainable and installable as a set of separate packages:

1. **Make changes in the right package.** Put a change in the category that owns the feature, configuration, or asset. Keep unrelated package changes separate where practical.
2. **Preserve the package layout.** Keep configuration and plugin files in their existing package-relative locations and retain their exact filenames and casing. Check references before renaming or moving anything.
3. **Keep package metadata in sync.** For package or dependency changes, update the relevant `manifest.json` files and the main package's dependency pins as needed. Ensure the JSON remains valid.
4. **Document user-visible changes.** Add a concise entry to the affected package's `CHANGELOG.md`; update its README when its purpose, setup, or behavior changes. Update the main package changelog when a release-level change affects the overall pack.
5. **Treat configs as curated defaults.** Preserve the configuration format expected by the owning mod. Avoid unrelated setting changes, and do not commit personal settings, credentials, or other private data.
6. **Validate the result.** Parse edited JSON, verify that referenced package names and versions match, and check that all added or moved files are under the intended package directory. When possible, install or test the affected package with the mod manager and confirm the game loads and functions as expected.
7. **Describe the change clearly.** In a pull request, list the affected package(s), summarize dependency or configuration changes, and report the checks or in-game testing performed.

There is no repository-wide build or test command, because this is a modpack (duh). For data and packaging changes, use the validation steps above.