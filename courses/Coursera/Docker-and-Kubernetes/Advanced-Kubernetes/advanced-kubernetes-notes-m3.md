# Advanced Kubernetes: Security and Large-Scale Deployments

## Module 3: Managing Configuration And Secrets
  
### Overview of the Section

Configuration Management  

![Configuration Management](images/Advanced-Kubernetes-M3-01-Configuration-Management.png)

- **ConfigMaps**
- **Secrets**
  
  
### Introduction to ConfigMaps in Kubernetes

- Allows us to decouple and inject configuration data into Pods.  
- ConfigMaps are persistent beyond Pod lifecycles.  
- Can be passed as env. vars. or mounted as files.  
- Data cannot exceed 1MB of data.  
- Pods must be in same namespace.  
- ConfigMaps can be set to immutable.__
- Specify with "data" key
  
[Configure Maps](images/Advanced-Kubernetes-M3-02-ConfigMaps-Specification.png)
  
  
### Lab: Color API - Implement v1.3.0
  

### Receiving External Color Information

  
### Lab: Passing Information from ConfigMaps via Environment Variables

First define a file "red-config.yaml" to create the ConfigMap Kubernetes kind which will be used to pass information via environmenmt variables:

	apiVersion: v1
	kind: ConfigMap
	metadata:
		name: red-config
		data:
			COLOR: red
  

Next, to illustrate the use of the above ConfigMap create an example Pod which uses eith the **env** key or the **envFrom** key to access the ConfigMap values:  

	apiVersion: v1
	kind: Pod
	metadata:
		name: red-color-api
	labels:
		app: red-color-api
	spec:
		containers:
		- name: color-api
		  image: delaray/color-api:1.3.0
		  
		  # Option 1:
		  envFrom:
		  - configMapRef:
			  name: red-config
			  
		  # Option 2:
		  env: 
		  - name: DEFAULT_COLOR
		    valueFrom:
				configMapKeyRef:
					name: red-config
					key: COLOR
					
	      ports:
		    - containerPort: 80
			
  
### Lab: Mounting ConfigMaps as Volumes
  
First define a file "green-config.yaml" to create the ConfigMap Kubernetes kind which will be used to pass information via Volumes:  



### Introduction to Secrets in Kubernetes
  
Secrets are encode-base64 but are unencrypted by default. Best practice dictates to encrypt them.

![Secrets in Kubernetes](images/Advanced-Kubernetes-M3-03-Secrets-Overview.png)
  


### Lab: Passing Information from Secrets via Environment Variables
  
Extremely similar to specification and treatment of ConfigMaps.  
  
Firt, as befor  we spcify ConfigMap definition. Here we optionally use different ConfigMaps for env varw as we did for files. This completely optional and is usually done to preserve readability and organization. Howewver defining a single ConfigMap for both env vars and files works just fine, we simply did not want to end up with mixed types under the data key.  

NB: To Kubernetes all is seen as key-value pairs with no understanding of the differences between env-vars and files as the value of the key.  

	apiVersion: v1
	kind: ConfigMap
	metadata:
		name: green-env-vars
	data:
		COLOR_CONFIG_PATH: /mnt/config/color.txt
	---
	apiVersion: v1
	kind: ConfigMap
	metadata:
		name: green-files
	data:
		color.txt: green
		hello-from-green.js: |
			console.log("Hello from ")
			console.log("The green config map")
			
Next, as before we create a Pod. This time we mount the ConfigMap as a Volume inside the  Pod at aparticular mount point, after which all files  will be available from within the Pod:  

	apiVersion: v1
	kind: Pod
	metadata:
	  name: green-color-api
	  labels:
		app: green-color-api
	spec:
	  containers:
	    - name: color-api
		  image: delaray/color-api:1.3.0
      envFrom: 
        - configMapRef:
			name: green-env-vars
      volumeMounts:
        - name: color-config
		  mountPath: /mnt/config
		  readOnly: true
      ports:
	    - containerPort: 80
	volumes:
	- name: color-config
	  configMap:
        name: green-files
  
Notice how the env vars are passed in using the env vars **envFrom** syntax abd the files are passed in as using a **volumes** key couplrd witj a **volumeMounts** syntax for the files  

Experience, preference and individual use cases will help decide which method to use as well as whether to separate them into different configMaps.  
  
  

### Lab: Mounting Secrets as Volumes
  
Use **kubectl create secret** to create secrets via the CLI. Consult help menu to see the various options for creating secrets:  

	kubectl create secret --help
	
	Create a secret with specified type.

	A docker-registry type secret is for accessing a container registry.

	A generic type secret indicate an Opaque secret type.

	A tls type secret holds TLS certificate and its associated key.

	Available Commands:
	docker-registry   Create a secret for use with a Docker registry
	generic           Create a secret from a local file, directory, or literal value
	tls               Create a TLS secret

	Usage:
	kubectl create secret (docker-registry | generic | tls) [options]

Example DB credentgials using kubectl CLI and literals  

	kubectl create secret generic db-creds 
		--from-literal=username=db_user
		--from-literal=password=db_pass
		
Examine secret using:  

	kubectl get secret db-creds -o yaml
	
	apiVersion: v1
	data:
	  password: ZGJfcGFzcw==
	  username: ZGJfdXNlcg==
	kind: Secret
	metadata:
	  creationTimestamp: "2026-12-30T16:32:34Z"
	  name: db-creds
	  namespace: default
	  resourceVersion: "2031987"
	  uid: 6baff987-5f1b-4cdd-be77-9f798cbf361f
	type: Opaque

	
Notice secrets are 64-encoded. Can see actualk value by decoding in the CLI:  

	echo "ZGJfcGFzcw" | base64 -d
	
	=> db_pass
	
NB: Don't commit bas64-encoded sensitive data as it can easily be decoded. Instead use some encryption technique.  

Example Pod manifest uses these secrets:  

	apiVersion: v1
	kind: Pod
	metadata:
	  name: busybox
	    labels:
          name: busybox
	spec:
	  containers:
        - name: busybox
		  image: busybox:1.36.1
		  command: 
		    - sh
			- '-c'
			- 'echo "$DB_USER" && echo "$DB_PASSWORD" && sleep 1800'
		
		  # Option 1:
		  env:
		    - name: DB_USER
              valueFrom:
			    secretKeyRef:
				  key: username 
				  name: db-creds
	        - name: DB_PASSWORD
			  valueFrom:
			    secretKeyRef:
				  key: password 
				  name: db-creds
				  
	       # Option 2
		   envFrom:
		     - secretRef:
				 name: db-creds
	
  
### Dialogue: Configuring Containers with Kubernetews ConfigMaps and Secrets

  
  
### Managing Configuration as Secrets-Assessment (Graded)



