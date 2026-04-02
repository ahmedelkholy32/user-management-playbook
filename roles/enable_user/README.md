enable_user
=========

Create or enable a user account, configure its authorized_keys file, and assign secondary groups

Role Variables
--------------

| Variable | Mandatory | Default | Ex | Description |
|:--------:|:---------:|:-------:|:--:|:-----------:|
| username | yes | | username=ansible | account username |
| groups_names | no | null | groups_names=sudo,admin,... | Set the user’s secondary groups. If no groups are provided, existing groups will remain unchanged |
| ssh_public_key | no | no | ssh_public_key=yes | Add or reset the user’s authorized_keys file. If set to **_yes_**, ensure your SSH public key is added to **_files/\<username\>_** |

Example Playbook
----------------

    - name: Manage the user account
      hosts: servers
      roles:
        - enable_user

You can include it according to certain conditions

    - name: Manage the user account
      hosts: servers
      tasks:
        - name: Enable the user
          include_role:
            name: enable_user
          when: user_action == 'enable'

License
-------

BSD-3-Clause

Author Information
------------------

* Author: Ahmed Elkholy
* Email: <ahmedelkholy89@gmail.com>
