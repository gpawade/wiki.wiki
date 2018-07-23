

## Google cloud

	$ export PROJECT_ID=$(gcloud config get-value core/project)

#### Build docker

	$ docker build -t gcr.io/${PROJECT_ID}/hello-dotnet:v1 .
  

	# run docker locally
	$ docker run -d -p 8080:8080 gcr.io/${PROJECT_ID}/hello-dotnet:v1

#### GCloud shell
	
	# push docker image to google registry
	$ gcloud docker -- push gcr.io/${PROJECT_ID}/hello-dotnet:v1


### create deployment
A kubernetes pod is a group of containers, tied together for the purposes of administration and networking. It can contain a single container or multiple. 

	$ kubectl run hello-dotnet \
    			--image=gcr.io/${PROJECT_ID}/hello-dotnet:v1 \
    			--port=8080


    $ kubectl get deployments
    $ kubectl get services
    $ kubectl get pods
	$ kubectl cluster-info
	$ kubectl config view
	$ kubectl get events
	$ kubectl logs <pod-name>


	


### Allow external traffic


	$ kubectl expose deployment hello-dotnet --type="LoadBalancer" --port=8080

	$ kubectl get services

#### Describing

	$ kubectl describe deployments
	$ kubectl describe pods


#### Namespace

- default namespace is `default` 


	# Get namespace
	$ kubectl get namespaces


	# Get pods in namespace...if not mentioned then default will get consider
	$ kubectl get pods  --namespace=test