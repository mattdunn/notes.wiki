## kubectl

* [Cheat sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

* List pods
  <pre>
  kubectl get pods -n NAMESPACE
  </pre>

* View pod logs
  <pre>
  kubectl logs POD_NAME -n NAMESPACE
  </pre>
  
* Start shell in a pod
  <pre>
  kubectl exec --namespace=NAMESPACE --stdin --tty POD_NAME -- /bin/sh
  </pre>

* Create secret
  <pre>
  kubectl create secret generic SECRET_NAME -n NAMESPACE --from-literal='ENVIRONMENT_VARIABLE_NAME=VALUE'
  </pre>