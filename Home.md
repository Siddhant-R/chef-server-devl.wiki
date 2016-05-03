# Welcome to the chef-server-devl wiki!
This REPO is NOT maintained by chef.
###WARNING
I am writing down some fixes to chef server source for some of the common issues that I have encountered.
Although I test this locally, solutions might not be done in the correct ethical way. This might break chef and this is no way meant to be used at production. Use this at your own risk.


#ISSUE 1
listed at https://github.com/chef/chef-server/issues/50
## Impossible to upload cookbooks if non-standard port is used
During cookbook uploads, the opscode-erchef service talks to bookshelf via the s3_url in its configuration file (/var/opt/opscode/opscode-erchef/etc/app.config). This configuration file is rendered via a template(opscode-omnibus/files/private-chef-cookbooks/private-chef/templates/default/oc_erchef.config.erb), a portion of which looks like:

{s3_url, "<%= node['private_chef']['nginx']['x_forwarded_proto'] %>://<%= @helper.vip_for_uri('bookshelf') %>"},
Thus, the rendered configuration file will have an s3_url like:

{s3_url, "https://localhost},

This NEGLECTS the non standard SSL port.

Fixed this by adding :<%= node['private_chef']['nginx']['ssl_port'] %>
###Status : Temporary Fix

