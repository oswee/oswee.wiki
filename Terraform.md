# Terraform

## Init

All environments should be applied in particular order. Same applies for teardown.

To execute Terraform modules you must be in `//terraform` directory.

```bash
cd ./terraform
```

```bash
terraform -chdir=environments/development/051-gitlab init
```

In case if there are issues with resolving providers/plugins, check DNS related stuff.
I had some issues while running PiHole "interceptor".

## Apply

```bash
terraform -chdir=environments/development/051-gitlab apply
```
