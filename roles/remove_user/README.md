remove_user
=========

Remove user account if it exists and kill all its processes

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
        - remove_user

You can include it according to certain conditions

    - name: Manage the user account
      hosts: servers
      tasks:
        - name: Remove the user
          include_role:
            name: remove_user
          when: user_action == 'remove'

License
-------

BSD-3-Clause

Author Information
------------------

* Author: Ahmed Elkholy
* Email: <ahmedelkholy89@gmail.com>
