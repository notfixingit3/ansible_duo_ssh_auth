# Deploy DUO for SSH

## Note: See extra/README.md 
If you want to first add a user that can bypass duo for future playbook runs  
If you change the username from ansible, make sure you add it to groups with !username

## To install
* Edit hosts file or use your own
* Edit vars/vars.yml and set your information from DUO Application Unix
* Additional settings can be set by editing templates/pam_duo.conf.j2 See: https://duo.com/docs/loginduo#duo-configuration-options
* ansible-playbook -i hosts tasks/main.yml

## Supported
* Ubuntu 22.04 (jammy)
* Ubuntu 24.04 (noble)
* Ubuntu 26.04 (resolute)
* AlmaLinux 9
* AlmaLinux 10
* Amazon Linux 2023

Amazon Linux 2027 is in public preview, but Duo does not publish packages for it yet

## Adding a new release
* Add the version to tasks/subtasks/check_supported.yml
* Add files/sshd_config_<suffix> and files/sshd_<suffix> (copy the closest existing OS and adjust)
* For Ubuntu the apt repo resolves automatically from the release codename
* For RHEL-family add the yum baseurl to the distro facts in tasks/subtasks/install.yml

## Change Log
11/27/2026 - Add 26.04 support, fix 24.04 sshd/pam never being deployed, replace deprecated apt_key  
11/27/2026 - Add AlmaLinux 9/10 and Amazon Linux 2023 support  
5/8/2025 - Bump for 24.04  
11/7/2023 - Verified working on DO and Azure  
11/4/2023 - Initial creation  


## Sometimes the lie is easier to live with ~ Tom