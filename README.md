# cicdgcp

##Task:

###Build and create artifact of an application using docker, GitHub action and GCP artifactory
###First create Workload identity federation in GCP, for that you should first create a service account which will connect with GitHub in cicd pipeline. 
###Then give proper permission to that WIF like repo-read access, git this service token as 'Artifact-Registry-Writer'. We should not use and store into GitHub any creds for the communication.

###Then Write GitHub action and mention permission as READ,write and also mention provider link into steps

# Cloud Run, Cloud Build and Logging/Monitoring

##The best way to practice these three services together is to build a small Python web API, use Cloud Build to package and deploy it automatically, and inspect its traffic and errors in Cloud Logging and Cloud Monitoring

### • Cloud Build: Takes your source code, packages it into a container image, and deploys it.
### • Cloud Run: Runs that container as a serverless web service that scales to zero when idle.
### • Cloud Logging & Monitoring: Automatically captures standard output (print()), HTTP request logs, latency, and error rates from your running container.

#How They Fit Together

###• Cloud Build: Takes your source code, packages it into a container image, and deploys it.
###• Cloud Run: Runs that container as a serverless web service that scales to zero when idle.
###• Cloud Logging & Monitoring: Automatically captures standard output (print()), HTTP request logs, latency, and error rates from your running container.
