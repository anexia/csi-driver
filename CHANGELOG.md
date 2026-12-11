# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

<!--
Please add your changelog entry under this comment in the correct category (Security, Fixed, Added, Changed, Deprecated, Removed - in this order).

Changelog entries are best in the following format, where scope is something like "generic client" or "lbaas/v1"
(for LBaaS API bindings). If the change isn't user-facing but still relevant enough for a changelog entry, add
"(internal)" before the scope.

* (internal)? scope: short description (pull request, author)

Some examples, more below in the actual changelog (newer entries are more likely to be good entries):
* generic client: List resources with a channel (#42, @LittleFox94)
* core/v1: added helper methods to tag resources (#122, @marioreggiori)
* (internal) generic client: add hook FilterRequestURLHook (#123, @marioreggiori)
* remove deprecated x/net/context (#345, @kkostial)

-->

### Added

* node: implement `NodeGetVolumeStats` and advertise the `VOLUME_STATS` capability, so kubelet
  exports the `kubelet_volume_stats_*` metrics for `csi.anx.io` volumes (#374, @ProbstenHias)
  
### Security

* Update Alpine and Go dependencies to resolve known vulnerabilities.

### Fixed

* deploy: tolerate all taints on the `csi-driver-anexia-node` DaemonSet, so volumes can be mounted on tainted nodes (#422, @ProbstenHias)
* Allow architecture-specific Alpine revisions of the `nfs-utils` package.
* Ensure privileged sanity tests can access `make` and the configured Go toolchain.
* Validate volume expansion requests, wait for asynchronous expansion, and retry temporarily blocked cleanup.
* Create missing target paths with `0750` permissions instead of an inaccessible `0000` directory.
* Exit with a non-zero status when the driver fails to start or terminates with an error.
* Reject `CreateVolume` requests with an empty list of volume capabilities.
* Shut the gRPC server down gracefully on `SIGINT`/`SIGTERM` and exit cleanly instead of being killed by the signal.
* Surface the engine error when `CreateVolume` is rejected and no volume with the same name exists, instead of reporting a misleading "not found".
* Advertise the `VolumeExpansion` `ONLINE` plugin capability so container orchestrators know volumes can be expanded while in use.
* Return `OUT_OF_RANGE` from `CreateVolume` and `ControllerExpandVolume` when the requested capacity range cannot be satisfied, instead of silently provisioning a smaller volume.
* Accept `CreateVolume` requests without a capacity range and fall back to the default volume size, as the CSI spec marks the field optional.

### Changed

* (internal) Document exported API types and clean up lint findings in internal packages (@ProbstenHias).
* (internal) Use proto getters, wrap errors with `%w` and remove shadowed variables in controller, node and server packages (@ProbstenHias).
* (internal) Add a `.golangci.yml` enabling additional linters and pin the golangci-lint version in CI (@ProbstenHias).
* Update the CSI sidecar images in the example deployment: `csi-provisioner` v6.3.0, `csi-attacher` v4.12.0, `csi-resizer` v2.2.1, `livenessprobe` v2.19.0 and `csi-node-driver-registrar` v2.17.0.

## [0.2.0] -- 2025-07-29

### Added

* Reprovision failed volumes automatically (#305, @nachtjasmin)

## [0.1.9] -- 2025-07-17

* Increase storage limit to 10TiB (@nachtjasmin) (@nachtjasmin)

## [0.1.8] -- 2025-06-25

### Fixed

* Add proper error check for volume mount paths (#298, @nachtjasmin)

## [0.1.6] -- 2025-05-22

Smaller style changes.

### Added

* Add support for volume expansion. (#291, @nachtjasmin)

  StorageClasses now support the `allowVolumeExpansion: true` parameter, allowing for an *online*
  resizing of existing PersistentVolumeClaims.

  Right now, the csi-resize container is just added as a sidecar to the existing controller.
  We plan to extract this into a separate deployment in the near future.

## [0.1.5] -- 2025-05-14

### Fixed

* Use klog library to fix the logs introduced in #286. (#290, @nachtjasmin)

## [0.1.4] -- 2025-05-12

### Added

* Add detailed logs for the whole CSI workflow to assist in debugging. (#286, @nachtjasmin)

## [0.1.3] - 2025-02-14

### Fixed

Our valentine's gift to you! A little update of all the dependencies. (#264, @nachtjasmin)

## [0.1.2] - 2024-02-05

### Fixed

* Ensure that IP address is set when querying the storage server interface (#223, @nachtjasmin)

## [0.1.1] - 2024-03-14

### Fixed
* Fixed csi-driver image version in deploy manifests

## [0.1.0] - 2024-02-05

### Added
* Initial release
