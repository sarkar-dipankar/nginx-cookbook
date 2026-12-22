[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

README

This is the code for
Nginx 1 Web Server Implementation Cookbook

https://www.packtpub.com/networking-and-servers/nginx-1-web-server-implementation-cookbook

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading.
2. Tag the release commit `vX.Y.Z` and push the tag (`git tag vX.Y.Z && git push origin vX.Y.Z`).
3. The Release workflow publishes a GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

The configuration files and scripts are released under the [MIT License](LICENSE).
