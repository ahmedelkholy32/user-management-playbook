enable_user
=========

Add or enable user account and add or reset authorized_keys file for it. Plus set its secondary groups

Role Variables
--------------

| Variable | Mandatory | Default | Ex | Description |
|:--------:|:---------:|:-------:|:--:|:-----------:|
| username | yes | | username=ansible | account username |
| groups_names | no | null | groups_names=sudo,admin,... | set secondary groups for user. if it doesn't set the groups don't affect |
| ssh_public_key | no | no | ssh_public_key=yes | Add or reset authorized_keys file for user. If set it to **_yes_**, must add your ssh public key to this file **_files/\<username\>_** |
| play_continue | no | no | play_continue=no | By default current play will be finished after run this role |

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
