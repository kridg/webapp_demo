[200~This repository contains the foundational frontend code for a basic workout tracking web application. The project is designed to help users log their daily fitness routines, including specific exercises, sets, and durations.

Currently, this repository holds the static assets (HTML and CSS) for the application interface. As the project evolves, it will connect to a backend infrastructure.

### Deployment Notes
As part of our infrastructure setup, this application is configured to be served using two distinct web server environments for testing and redundancy: Nginx and Apache.

**Nginx Configuration:**
Nginx is utilized as the primary web server for its high performance. The configuration file (`nginx.conf`) sets up a virtual host that listens on port 80. It designates the `index.html` file as the root document and includes specific error handling for 404 responses. Access and error logs are isolated for easier debugging.

**Apache Configuration:**
For fallback and testing, Apache is configured to run on port 8080. The `apache.conf` file outlines the virtual host setup. We also leverage an `.htaccess` file to enable the `mod_rewrite` module, allowing us to enforce specific URL redirections, such as routing `/home` directly to the root path. This dual-server setup ensures we understand the deployment nuances of both platforms.~
