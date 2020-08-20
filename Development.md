# Menu
[Home](https://github.com/oVirt/ovirt-ansible-collection/wiki)

# Development

## Release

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
                "cmd": "echo ${workspaceFolder} | awk -F'/' '{$NF == ovirt-ansible-collection}' &&  rm -rf ~/.ansible/collections/ansible_collections/ovirt/ovirt/ &&  sh ${workspaceFolder}/build.sh build ovirt ~/.ansible/collections/ansible_collections/ovirt/ovirt"
            }
        ]
    },
```

- It automatically checks if you are in the correct directory and if you are saving something it will do the build of the project.
- This makes it easier because the developer does not need to every time update the build but it is done automatically for him.