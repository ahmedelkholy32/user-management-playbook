disable_user
=========

Disable user account if it exists and kill all its processes

Role Variables
--------------

| Variable | Mandatory | Default | Ex | Description |
|:--------:|:---------:|:-------:|:--:|:-----------:|
| username | yes | | username=ansible | account username |
| play_continue | no | no | play_continue=no | By default current play will be finished after run this role |

Example Playbook
----------------

    - name: Manage the user account
      hosts: servers
      roles:
        - disable_user

You can include it according to certain conditions

    - name: Manage the user account
      hosts: servers
      tasks:
        - name: Disable the user
          include_role:
            name: disable_user
          when: user_action == 'disable'

License
-------

BSD-3-Clause

Author Information
------------------

* Author: Ahmed Elkholy
* Email: <ahmedelkholy89@gmail.com>
