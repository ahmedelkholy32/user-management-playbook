user-management-playbook
========================

Manage user on all/certain servers. Such as:

- Ensure user account exists and enables on set of servers.
- Add or reset authorized_keys file for user.
- Set secondary groups for user.
- Disable user account for certain groups/hosts and kill all its processes.
- Remove user account for certain groups/hosts and kill all its processes.

Playbook Structure
------------------

    user-management-playbook
    ├── ansible.cfg
    ├── ansible.cfg.example
    ├── .git
    ├── .gitignore
    ├── helper.yml
    ├── inventory
    ├── inventory.example
    ├── README.md
    ├── roles
    │   ├── disable_user
    │   │   ├── defaults
    │   │   │   └── main.yml
    │   │   ├── meta
    │   │   │   └── main.yml
    │   │   ├── README.md
    │   │   └── tasks
    │   │       └── main.yml
    │   ├── enable_user
    │   │   ├── defaults
    │   │   │   └── main.yml
    │   │   ├── files
    │   │   │   └── .gitkeep
    │   │   ├── meta
    │   │   │   └── main.yml
    │   │   ├── README.md
    │   │   └── tasks
    │   │       └── main.yml
    │   └── remove_user
    │       ├── defaults
    │       │   └── main.yml
    │       ├── meta
    │       │   └── main.yml
    │       ├── README.md
    │       └── tasks
    │           └── main.yml
    ├── secrets
    │   └── .gitkeep
    └── user-management.yml

Playbook Variables
--------------

| Variable | Mandatory | Default | Ex | Description |
|:--------:|:---------:|:-------:|:--:|:-----------:|
| servers | yes | localhost | servers=group1,host1 | list of hosts and groups where tasks should be run. This list should be selected from inventor |
| user_action | yes | | user_action=enable | Determine the action(enable, disable, or remove) |
| username | yes | | username=ansible | account username |
| groups_names | no | null | groups_names=sudo,admin,... | set secondary groups for user. if it doesn't set the groups don't affect |
| ssh_public_key | no | no | ssh_public_key=yes | Add or reset authorized_keys file for user. If set it to **_yes_**, must add your ssh public key to this file **_roles/enable_user/files/\<username\>_** |
| play_continue | no | no | play_continue=no | By default current play will be finished after run one role |

Playbook Syntax
---------------

Add and enable user for certain hosts/groups:

    ansible-playbook user-management.yml -e servers=<group1,host1,...> -e username=<username> -e user_action=enable -e groups_names=<group1,group2,...> -e ssh_public_key=<yes>

Enable user on certain hosts/groups:

    ansible-playbook user-management.yml -e servers=<group1,host1,...> -e username=<username> -e user_action=enable

Add or reset authorized_keys file

    ansible-playbook user-management.yml -e servers=<group1,host1,...> -e username=<username> -e user_action=enable -e ssh_public_key=yes

Set secondary groups for user

    ansible-playbook user-management.yml -e servers=<group1,host1,...> -e username=<username> -e user_action=enable -e groups_names=<group1,group2,...>

Disable user for certain hosts/groups:

    ansible-playbook user-management.yml -e servers=<group1,host1,...> -e username=<username> -e user_action=disable

Remove user for certain hosts/groups:

    ansible-playbook user-management.yml -e servers=<group1,host1,...> -e username=<username> -e user_action=remove

License
-------

BSD-3-Clause

Author Information
------------------

- Author: Ahmed Elkholy
- Email: <ahmedelkholy89@gmail.com>
