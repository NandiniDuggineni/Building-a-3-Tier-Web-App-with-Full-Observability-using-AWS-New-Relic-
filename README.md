# Building-a-3-Tier-Web-App-with-Full-Observability-using-AWS-New-Relic
Frontend Tier: Static Hosting with S3 + CloudFront

I configured an S3 bucket to host the static website:
login.html, signup.html, index.html for user interaction
Static assets like CSS, JS, and toy images
Public access via bucket policy

Login and Signup Pages
Users can register via the signup page.
Authenticated users are routed to the homepage to explore toy listings.
HTML forms are wired to submit data to the Flask backend API.

Backend Tier: Flask App on EC2 (Ubuntu)
I launched a Free Tier Ubuntu EC2 instance to host the Flask application. The stack includes:
Gunicorn: WSGI server for running the Flask app
NGINX: Acts as a reverse proxy
HTTPS: Enabled using a self-signed certificate

Key API Endpoints:
/login → Authenticates users
/toys → Fetches the toy catalog from the database

Security Groups:
Opened ports 22 (SSH), 80 (HTTP), 443 (HTTPS), and 5000 (internal only)

Database Tier: Amazon RDS MySQL
For structured storage, I provisioned a MySQL instance on Amazon RDS.
Stores user credentials, toy inventory, session data
Secured via private security group, only accessible from EC2
Database connectivity established using mysql.connector and SQLAlchemy

Schema Design:
A toy image metadata table links backend logic with the S3-hosted images on the frontend.

Authentication Flow 
User submits login/signup data from the S3-hosted frontend
Flask backend processes and validates data
User details are securely stored/retrieved from RDS
Successful login leads users to the main catalog page 

Observability with New Relic
Step 1: New Relic Python APM Agent
Installed and configured in the Flask environment using newrelic.ini
Captures:Web transaction times, Error rates, Database query durations

Step 2: Infrastructure Agent on EC2
Tracks:
CPU, memory, disk I/O, and network
Helps identify resource bottlenecks and maintain uptime

Step 3: Synthetics (Scripted Browser)
Simulates real user journeys across frontend flows
Useful for proactive alerting and performance testing

Metrics Dashboard
I created a custom dashboard in New Relic to track critical KPIs:

🔹 APM Metrics: Web transaction response time, Error rate, Database query duration

🔹 Infrastructure Metrics: CPU utilization, Memory usage

Disk I/O
All telemetry data is visualized on interactive charts, enabling data-driven decisions.

