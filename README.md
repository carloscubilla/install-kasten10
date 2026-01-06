# install-kasten10

#### 1. Verificaciones iniciales
```powershell
oc version
oc whoami
oc get nodes
oc get sc

```


#### 2. Verificar Helm
```powershell
helm version
```


#### 3. Agregar el repositorio de kasten
```powershell
helm repo add kasten https://charts.kasten.io/
helm repo update
```


#### 4. Verificamos si existe
```powershell
helm search repo kasten
```


#### 5. Ejecutar Pre-flight Checks
```powershell
curl https://docs.kasten.io/downloads/8.0.15/tools/k10_primer.sh | bash
```


#### 6. Crear el namespace en OpenShift
```powershell
oc create namespace kasten-io
```


#### 7. Permisos de seguridad
```powershell
oc adm policy add-scc-to-user privileged \
  system:serviceaccount:kasten-io:k10-k10
```



#### 8. Identificar la StorageClass correcta
```powershell
oc get sc
```


#### 9. Instalar Veeam Kasten K10
```powershell
helm install k10 kasten/k10 \
  --namespace kasten-io \
  --set global.persistence.storageClass=<storage-class> \
  --set auth.tokenAuth.enabled=true
```











