# Official sysbox-deploy-k8s image with our sysbox-fs build in place of the
# upstream one (see mia/README.md). The rest of the image is unchanged.
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

# The installer compares SYSBOX_VERSION with the version recorded on the node
# (/var/lib/sysbox-deploy-k8s/sysbox_installed_version) and reinstalls the
# binaries when they differ, so every image of ours needs its own value.
ARG sysbox_version
ENV SYSBOX_VERSION=${sysbox_version}

COPY sysbox-fs /opt/sysbox/bin/generic/sysbox-fs
