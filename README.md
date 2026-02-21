# soc_lab_in_linux
![SOC Lab](https://img.shields.io/badge/Project-SOC_Laboratory-red?style=for-the-badge&logo=fortinet)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=for-the-badge&logo=kibana&logoColor=white)
![Filebeat](https://img.shields.io/badge/Filebeat-005571?style=for-the-badge&logo=elasticstack&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

1. Overview

The foundation of any functional Security Operations Center (SOC) is the creation of a robust environment dedicated to log ingestion and analysis. This project focuses on deploying a centralized logging infrastructure to monitor system activity and detect potential security threats.

The stack consists of three core components:

    Elasticsearch: The backend engine used as the primary data store and search tool for all ingested logs.

    Kibana: The visualization layer providing a user-friendly and intuitive interface for data exploration and dashboarding.

    Filebeat: A lightweight log shipper responsible for reading local log files and forwarding them to the Elastic stack for processing.
2. Installation and Initial Configuration

The first step involves installing the core packages from the official Elastic repositories.
Package Installation

Run the following command to install the search engine and the visualization platform:
Bash

sudo apt install elasticsearch kibana

Security Credentials & Tokens

Upon successful installation, the system generates critical security information. It is essential to note these commands, as they are required for the initial setup and cluster integration:

    Resetting Admin Password: To set or reset the password for the default elastic superuser:
    Bash

/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic

Kibana Enrollment: To generate a secure token for connecting Kibana to the Elasticsearch cluster:
Bash

/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana

Node Enrollment: To add additional nodes to the Elasticsearch cluster:
Bash

    /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s node

    Important: Keep these commands handy. You will need to execute them after starting the services to finalize the secure handshake between components.
3. Service Management and Activation

With the packages installed, the next step is to enable and start the system services, followed by secure initialization.
Enabling and Starting Services

To ensure the SOC components start automatically upon system boot and begin running immediately, execute the following commands:
Bash

# Enable and start Elasticsearch
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch

# Enable and start Kibana
sudo systemctl enable kibana
sudo systemctl start kibana

# Enable and start Filebeat
sudo systemctl enable filebeat
sudo systemctl start filebeat

Secure Handshake and Credential Management

After the services are up and running, the security tokens and passwords must be generated to link the stack components:

    Administrative Access: Reset the elastic user password and save it in a secure location.
    Bash

/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic

Kibana Integration: Generate the enrollment token required for the first-time web interface setup.
Bash

    /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana

    SOC Note: Saving these results is critical. The enrollment token is time-sensitive and serves as the "handshake" that allows Kibana to communicate securely with the encrypted Elasticsearch backend.
4. Accessing the Web Interface

Once the services are active, the SOC environment becomes accessible through the browser. This is where the configuration of dashboards and log monitoring takes place.
Initial Login

    URL: Navigate to http://localhost:5601.

    Kibana Enrollment: If prompted for an enrollment token, use the one generated earlier:
    Bash

    /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana

    Authentication: Use the default superuser credentials:

        Username: elastic

        Password: (The password generated during the reset step).

Verification

After logging in, you will be greeted by the Elastic Home page. This confirms that the secure communication between Kibana and Elasticsearch is correctly established.

5. Final Configuration: Log Ingestion

To complete the setup, Filebeat must be configured to securely communicate with the Elasticsearch backend. Since modern versions of the Elastic Stack use SSL/TLS by default, we must point Filebeat to the correct certificates and credentials.
Configuring filebeat.yml

Edit the configuration file located at /etc/filebeat/filebeat.yml and update the output.elasticsearch section as follows:
YAML

output.elasticsearch:
  hosts: ["https://localhost:9200"]
  protocol: "https"
  username: "elastic"
  password: "YOUR_PASSWORD" # Replace with your actual elastic password
  ssl.certificate_authorities: ["/etc/elasticsearch/certs/http_ca.crt"]

Applying Changes

After saving the configuration, restart the service to initialize the connection:
Bash

sudo systemctl restart filebeat

6. Lab Readiness & Conclusion

Your SOC Laboratory is now fully operational. By navigating to the Observability or Security tabs in Kibana, you can verify that logs from your Linux system are being ingested in real-time.

Key Features of your new Lab:

    Centralized Logging: All system events are indexed and searchable.

    Security Monitoring: Encrypted communication between all stack components via SSL/TLS.

    Scalability: You can now add more "Beats" (like Winlogbeat or Packetbeat) to monitor other hosts in your network.
