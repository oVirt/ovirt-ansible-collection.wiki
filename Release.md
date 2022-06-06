# Release
- Build your project `./build.sh build ovirt ~/.ansible/collections`
- Change your directory `cd ~/.ansible/collections/ovirt/ovirt`
- Update changelog by running `antsibull-changelog release`
- In `build.sh` change `MILESTONE` to "" and `RPM_RELEASE` to "1"
- Add changelog to `ovirt-ansible-collection.spec.in`
## GitHub
- Create release PR and merge it ([example](https://github.com/oVirt/ovirt-ansible-collection/pull/513))
- Create GitHub release with all resources from PR CI ([example](https://github.com/oVirt/ovirt-ansible-collection/releases/tag/2.0.4-1))
- Create post release PR and merge it ([example](https://github.com/oVirt/ovirt-ansible-collection/pull/514))
## Galaxy
- Upload ovirt-ovirt-X.Y.Z.tar.gz from PR to the galaxy
