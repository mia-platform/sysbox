# mia-platform build of sysbox-deploy-k8s

This branch is Sysbox v0.7.2 with `sysbox-fs` built from
[mia-platform/sysbox-fs](https://github.com/mia-platform/sysbox-fs), branch
`mia/v0.7.2`: upstream v0.7.2 plus
[nestybox/sysbox-fs#144](https://github.com/nestybox/sysbox-fs/pull/144), the
proposed fix for the `fuse_flush` deadlock of
[nestybox/sysbox#1018](https://github.com/nestybox/sysbox/issues/1018).
Ticket: MMS-122.

The image is the official `sysbox-deploy-k8s` of the same release, pinned by
digest, with only `/opt/sysbox/bin/generic/sysbox-fs` replaced and
`SYSBOX_VERSION` set to the tag in `IMAGE_TAG`. It is built by
`.github/workflows/mia-sysbox-deploy-k8s.yml`:

- every push to a `mia/*` branch builds and checks the image;
- pushing a git tag equal to `IMAGE_TAG` (`git tag v0.7.2-0-mia.1 && git push
  origin v0.7.2-0-mia.1`) also pushes it to
  `ghcr.io/mia-platform/sysbox-deploy-k8s:<IMAGE_TAG>` (login with the
  workflow's `GITHUB_TOKEN`), and fails if that tag already exists.

For a new build, bump `IMAGE_TAG` (`v0.7.2-0-mia.2`, …): the installer
reinstalls the binaries on a node only when `SYSBOX_VERSION` differs from the
version it recorded there.

To drop the patch, go back to the upstream image as soon as a release
includes the fix.
