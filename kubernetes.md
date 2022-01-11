## kubectl

* [Cheat sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

* List pods
  <pre>
  kubectl get pods 
  </pre>

* View pod logs
  <pre>
  kubectl logs POD_NAME
  </pre>
  
* Start shell in a pod
  <pre>
  kubectl exec --stdin --tty POD_NAME -- /bin/sh
  </pre>

* Create secret
  <pre>
  kubectl create secret generic SECRET_NAME --from-literal='ENVIRONMENT_VARIABLE_NAME=VALUE'
  </pre>