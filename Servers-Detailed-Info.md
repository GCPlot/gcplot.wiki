Currently, we have 4 production servers: UI (gcplot.com), Application (gs-eu-1.gcplot.com), Cassandra + OrientDB (odb.gcplot.com, csd.gcplot.com), Graphite (graphite.gcplot.com)

They are fully managed by Ansible. 

We need to have HTTPS only for public interactions, so only for UI and Application. 

#UI 

Running by Apache2 server, having next configs:

- Site config (https://github.com/dmart28/gcplot-infrastructure/blob/master/roles/ui/files/000-default.conf)
- Apache global config (https://github.com/dmart28/gcplot-infrastructure/blob/master/roles/ui/files/apache2.conf)

Whole role is here - https://github.com/dmart28/gcplot-infrastructure/tree/master/roles/ui

# Application

Have Nginx as a reverse proxy, having next configs:

- Proxy configs (https://github.com/dmart28/gcplot-infrastructure/blob/master/roles/gcserver/templates/nginx.conf.j2)
- Nginx configs (https://github.com/dmart28/gcplot-infrastructure/blob/master/roles/gcserver/templates/nginx.j2)

Whole role is here - https://github.com/dmart28/gcplot-infrastructure/tree/master/roles/gcserver


In role all logic is concentrated in /tasks/main.yml file.