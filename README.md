# cicdgcp
###Task:
###Build and create artifact of an application using docker, GitHub action and GCP artifactory
##First create Workload identity federation in GCP, for that you should first create a service account which will connect with GitHub in cicd pipeline. 
##Then give proper permission to that WIF like repo-read access, git this service token as 'Artifact-Registry-Writer'. We should not use and store into GitHub any creds for the communication.

##Then Write GitHub action and mention permission as READ,write and also mention provider link into steps
