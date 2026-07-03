This project has the objective of testing the students skills learned through the bootcamp by developing three backends to host a webpage using three main functionalities found over GCP: GCE, GKE, and Cloud Run.

The point of using cloud services is to ensure full availability of the webpage and guarantee scalability over time so that services automatically increase their capabilities based on the customer's flow.

A list of tasks performed by the team members is shown below:

**[Daniel Pineda (xWF)](mailto:pinedadaniel@google.com) :** 

- Finish: VPC  
- Finish: Firewall Rules  
- On Going: GCE Deployment Engineering.  
- Pending: Container Creation.

**[Alexis Calderon (xWF)](mailto:alexiscalderon@google.com):**  
\-Setting Code and DockerFile  
	\*Update Visuals to match the requirements of the page.(Done)  
	\*Creating docker file.(Done)  
	\*Uploading to Artifact Registry.(Done)

\-Commands and tools used:   
	\-To get the webpage:  
git clone [https://github.com/Dytox/restaurante-delivery/tree/feat-Homepage](https://github.com/Dytox/restaurante-delivery/tree/feat-Homepage)  
\-nano to edit files in the webpage and dockerfile.  
\-To save docker image in Artifact Registry:  
	\*Repository Creation:  
gcloud artifacts repositories create alexiscalderon \--repository-format=docker     \--location=us-central1 \--description="GCP Project Repository" 

\*Image Upload:  
gcloud builds submit \--region=us-central1 \--tag us-central1-docker.pkg.dev/oasanchez-group2-dev-500613/alexiscalderon/webapp:latest

\-Cloud Run deployment over UI settings:  
	\*Docker Port chosen: 80  
	\*Autoscale

\-GKE deployment over UI settings:  
	\*Autopilot  
	\*Port 80 traffic allowed  
	\*Region: us-central1  
\*Default node zones: 	  
\-us-central1-a  
\-us-central1-b  
\-us-central1-c  
\-us-central1-f

**[Ricardo Cornejo (xWF)](mailto:ricardocornejo@google.com):**

- Creating the instances  
- gcloud compute instances GCE     \--us-central1-b \--machine-type=e2-small     \--tags=network-lb-tag     \--image-family=debian-12     \--image-project=debian-cloud     \--metadata=startup-script='\#\!/bin/bash  
-     apt-get update  
-     apt-get install apache2 \-y  
-     service apache2 restart  
- Working with Alexander on the firewall rules and testing th VM  
- Installing docker 