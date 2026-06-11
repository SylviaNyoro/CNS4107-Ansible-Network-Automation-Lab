# CNS4107 Ansible Network Automation Lab

## Student Information

Name: Sylvia Nyoro

## What Worked

Was able to complete lab with Ubuntu as the Ansible control node on WSL. Installing Ansible and required collections, and a working project structure was made. Successful connection to the Cisco DevNet IOS XE sandboxes was achieved, with the necessary inventory, group variables, and host variables set properly.

Some automation tasks were accomplished successfully, those are:

Using the `cisco.ios.ios_command` operating command.
The facts information for gathering includes device facts.Gathering device facts is part of the facts information gathered.
Configuring the running configuration backups.
* Local rendering of configurations with Jinja2 templates
* Resource modules – both rendered and gathered
Producing reports and output files from gathered data.

## What Failed and How It Was Fixed

### Collection Installation Errors

The names of the collections copied from the PDF had formatting problems, which resulted in installation not working. The collection names were corrected and installed successfully with ansible-galaxy collection install.

### Callback Plugin Error

The YAML callback plugin used in the lab instructions is not supported by the current version of Ansible that you're using. Ansible.cfg was updated with the current Ansible release's configuration for callbacks.

The inventory and variable issues are appropriate.The inventory and variable issues are correct.

Some playbooks had problems at the beginning, due to the fact that the necessary variable like `ansible_network_os` was not loaded correctly. This was solved by checking inventory files and explicitly specifying connection details as needed.

### Connection Type Errors

Some playbooks tried to work without the network connection plugin in place, using a standard SSH connection. The following was used to resolve this:

```yaml
ansible_connection: ansible.netcommon.network_cli
ansible_network_os: cisco.ios.ios
```

### Git Repository Issues

The problem was that there wasn't any user information set up for the git user and there was no commit yet in the repository to push to the remote. The problem was solved by setting up the Git username and email, making a commit and connecting the repository to GitHub.

## What I Learned

This lab offered hands-on experience with network automation with Ansible and Cisco IOS XE devices. I learned how to:

Install and configure Ansible in WSL environment
Store and manipulate inventories, variables and host variables
Run network devices' read-only automation tasks safely.
Collect and save detailed device data
Create and store configurations and reports using Jinja2 templates.
Use rendered and gathered states to work with Ansible resource modules
Troubleshoot common Ansible, YAML and connectivity problems
Apply Git and GitHub for managing and submitting automation projects

## Conclusion

The lab was successful in proving a sample demonstration of how Ansible can be used to automate network management tasks in a safe fashion for automation. The exercises helped me gain a better understanding of infrastructure automation, configuration management, reporting and version control within a networking environment.
