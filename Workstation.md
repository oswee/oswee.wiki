Workstation configuration is handled by oswee.custom Ansible collection located at Ansible directory of this repository.

Setup is organized into two parts, `base` and `dev`.
Base config contains things like fonts, desktop environment, shell and other generic things of operating system.
Dev config contains tooling for development.
Look into `playbooks` to see what tools are included into each environment.

All tasks are organized into roles.
Every role is tagged, so that you can call only one specific role or even task if you want to save some time by not running entire playbook.
