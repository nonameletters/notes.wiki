**Add role to existing node:**
`kubectl label node [NODE_NAME] node-role.kubernetes.io/[ROLE]=[KEY]`
> NODE_NAME = Name of the node you want set up ROLE
> ROLE = worker/control-plane
> KEY = any string for example 'worker'

