KUBECONFIG :=$(HOME)/.kube/config

create:
	@KUBECONFIG=$(KUBECONFIG) kubectl apply -f jenkins-namespace.yaml
	@KUBECONFIG=$(KUBECONFIG) kubectl apply -f jenkins-deployment.yaml
	@KUBECONFIG=$(KUBECONFIG) kubectl apply -f jenkins-account.yaml

delete:
	@KUBECONFIG=$(KUBECONFIG) kubectl delete -f jenkins-account.yaml
	@KUBECONFIG=$(KUBECONFIG) kubectl delete -f jenkins-deployment.yaml
	@KUBECONFIG=$(KUBECONFIG) kubectl delete -f jenkins-namespace.yaml
