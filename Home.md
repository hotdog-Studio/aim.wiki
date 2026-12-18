# AIM: Automatic Import Machine

AIM imports photos and videos from memory cards, cameras, a drop folder and browser uploads, checks every copy, and sends them to folders, Immich, rclone remotes, restic and other destinations.
The code, the issues and the releases are in the [repository](https://github.com/hotdog-Studio/aim); its [README](https://github.com/hotdog-Studio/aim#readme) is the front page.

## Pages

- [Installing and upgrading](Installing-and-Upgrading): Install and run AIM: Docker, the Windows app, cameras over FTP, upgrades.
- [User manual](User-Manual): Every setting and behaviour, source by source and destination by destination.
- [Architecture](Architecture): How the worker, the web app, the desktop shell and the shared core fit together.
- [Plugins](Plugins): Add a source, a destination or a transform.
- [HTTP API](HTTP-API): Signing in, and every operation of the HTTP API.
- [Testing](Testing): The test layers, the preflights and how to run them.
- [Versioning and releases](Versioning-and-Releases): The version numbers, and how a release is made.
- [Accessibility](Accessibility): What the web UI does for accessibility, and its known exceptions.
- [Demo](Demo): Try AIM without hardware.
- [Contributing](Contributing): Set up, test and open a pull request.
- [Changelog](Changelog): What each release changed.

These pages are generated from the `docs/` folder of the repository (`scripts/wiki.mjs`). To change one, change the file there: an edit made on the wiki is overwritten.
