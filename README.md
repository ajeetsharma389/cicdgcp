# cicdgcp

### Task 1:

### Build and create artifact of an application using docker, GitHub action and GCP artifactory


### First create Workload identity federation in GCP, for that you should first create a service account which will connect with GitHub in cicd pipeline. 


### Then give proper permission to that WIF like repo-read access, git this service token as 'Artifact-Registry-Writer'. We should not use and store into GitHub any creds for the communication.


###Then Write GitHub action and mention permission as READ,write and also mention provider link into steps


# Cloud Run, Cloud Build and Logging/Monitoring


## The best way to practice these three services together is to build a small Python web API, use Cloud Build to package and deploy it automatically, and inspect its traffic and errors in Cloud Logging and Cloud Monitoring

### • Cloud Build: Takes your source code, packages it into a container image, and deploys it.
### • Cloud Run: Runs that container as a serverless web service that scales to zero when idle.
### • Cloud Logging & Monitoring: Automatically captures standard output (print()), HTTP request logs, latency, and error rates from your running container.

# How They Fit Together

###• Cloud Build: Takes your source code, packages it into a container image, and deploys it.
###• Cloud Run: Runs that container as a serverless web service that scales to zero when idle.
###• Cloud Logging & Monitoring: Automatically captures standard output (print()), HTTP request logs, latency, and error rates from your running container.

### Task 2:

## Build a small web service behind a load balancer, with its database in Cloud SQL on private networking. So this will cover Cloud Sql, Networking and LoadBalancer

### * ✅ Tier 3 (Database): Private Cloud SQL PostgreSQL (10.91.112.3) isolated from the internet.
### * ✅ Tier 2 (Application/Web): Private e2-micro VM in your MIG (instance-group-lab-92qw) running nginx on port 80 and connecting privately via psql.
### * ⬜ Tier 1 (Public Entry Point): Global Application Load Balancer + Firewall Rule for Load Balancer/Health Checks.

``` User’s browser
    │ HTTPS
    ▼
  External Application Load Balancer
    │ HTTP to healthy backends
    ▼
  Managed Instance Group (web VMs)
    │ Private IP connection
    ▼
  Cloud SQL (private IP, no public IP)
```

### To master Networking, Cloud SQL, and Load Balancers together, you will build a standard 3-tier production architecture:
a public Global Application Load Balancer accepts internet traffic and forwards it to your private Managed Instance Group (MIG), 

which in turn queries a private Cloud SQL database over Google’s internal network.


