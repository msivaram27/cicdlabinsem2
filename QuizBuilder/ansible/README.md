Prerequisites
-------------
- Kubernetes cluster context configured (e.g., `kubectl get ns` works)
- Docker available on the same machine as Ansible
- Ansible 2.15+ and these collections:

```
ansible-galaxy collection install -r requirements.yml
```

Variables (group_vars/all.yml)
------------------------------
- `namespace`: Kubernetes namespace to deploy into
- `backend_image`, `frontend_image`: image tags to build/deploy
- `db_*`: MySQL settings
- `*_node_port`: NodePort values (adjust for your cluster)

Build and Deploy
----------------

```
ansible-playbook -i inventory/hosts.yml site.yml
```

Access
------
- Frontend: NodePort `frontend_node_port` on any node (e.g., http://127.0.0.1:30080)
- Backend API: exposed on `backend_node_port` (http://127.0.0.1:30096/api)

Notes
-----
- Frontend container proxies `/api` to the backend service inside the cluster.
- To enable ingress, set `enable_ingress: true` and set `ingress_host`.

