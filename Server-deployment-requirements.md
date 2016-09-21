Deployment process is rather simple:
 - Combine a new jar of server
 - Upload it to the special folder on server
 - Symlink it
 - Restart 'gcplot-server' service

That said, 'gcplot-server' service and gcplot.properties configuration should be already presented on the target server by Ansible.

What is needed by our server:
 - Running Cassandra (for logs and analyses)
 - Running OrientDB (for all the other stuff)
 - Dedicated S3 storage
 - Graphite

Also they deploy should support 'scratch' mode, which should be used against clean machines -- it will run everything required in the Docker, create gcplot.properties file, and run the server with all those settings.