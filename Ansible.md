Asible is used for this project infrastructure management

# Skeleton

# Molecule

Molecule is used for Ansible role and playbook testing

## Scenario

```bash
echo `test`
```

If scenario with multiple instances is used, you can limit which instances and which task tags will be used.
```bash
molecule --base-config .config/molecule/config.yml converge -s prod -- --limit workstations --tags sway
```
