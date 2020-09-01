## Release
- Update changelog by running `antsibull-changelog release`
- Create release PR and merge ([example](https://github.com/oVirt/ovirt-ansible-collection/pull/83))
- Create GitHub release with all resources from PR CI ([example](https://github.com/oVirt/ovirt-ansible-collection/releases/tag/1.1.1))
- Create post release patch ([example](https://github.com/oVirt/ovirt-ansible-collection/commit/919c468e0a74d74c9f789d08884424902bc23564))
- Upload ovirt-ovirt-X.Y.Z.tar.gz from PR to the galaxy
- Upload **TODO** to automation hub

## Migrating and adding roles
- Add your role to ovirt-ansible-collection/roles/**role_name** [Example](https://github.com/oVirt/ovirt-ansible-collection/pull/69)
- Rename the role to have all lowercase letters and use _ instead of - in the name. 
- Remove all unnecessary files from the role, anything from the old projects like CI scripts... 
- The role must go through all CI tests
- Add changelog fragment
- Remove `filter_plugins` and move the filter to the collection filter `plugins/filter/ovirtvmip.py`
- Use FQCN modules for outside modules like `ansible.builtin.debug` ([ansible.builtin](https://docs.ansible.com/ansible/devel/collections/ansible/builtin/)) or add `ansible.builtin` collection ([Example](https://github.com/oVirt/ovirt-ansible-collection/pull/69/commits/0b9b35d34254f3888af587fa655b5869de3a0cc5))
- Add to all examples
```yaml
  roles:
    - role_name
  collections:
    - ovirt.ovirt
```

## Testing

- Every time when testing the module/role run `./build.sh build ovirt ~/.ansible/collections/ansible_collections/ovirt/ovirt`
- When testing use
```yaml
  collections: 
    - ovirt.ovirt
```

### VS Code testing help
- Install `emeraldwalk.runonsave` Extention.
- Add to your settings.json this JSON config.

```json
    "emeraldwalk.runonsave": {
        "commands": [
            {
                "cmd": "[ $(basename $workspaceFolder) = ovirt-ansible-collection ] &&  rm -rf ~/.ansible/collections/ansible_collections/ovirt/ovirt/ && sh ${workspaceFolder}/build.sh build ovirt ~/.ansible/collections/ansible_collections/ovirt/ovirt"
            }
        ]
    },
```

- It automatically checks if you are in the correct directory and if you are saving something it will do the build of the project.
- This makes it easier because the developer does not need to every time update the build but it is done automatically for him.