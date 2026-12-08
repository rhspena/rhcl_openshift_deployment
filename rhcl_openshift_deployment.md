# Despliegue de Red Hat Connectivity Link (RHCL) + Service Mesh 3

### **Paso 1: Crear los Namespaces Base**

1. Crea los namespaces necesarios (desde la consola en **Administration > Namespaces** o por CLI):

   * `istio-csr` (Agente de CSR)

   * `istio-system` (Plano de control de Service Mesh)

   * `istio-cni` (Plugin CNI de Istio para Multus)

   * `ingress-gateway` (Pasarelas de entrada)

   * `rhcl-system` (Controladores de Red Hat Connectivity Link)

   * `httpbin-demo` (Aplicación de prueba)

2. Habilita la inyección automática de sidecars en `httpbin-demo`:

```bash
oc label namespace httpbin-demo istio-injection=enabled
```

### **Paso 2: Instalar los Operadores Principales**

1. Ve a **Operators > OperatorHub**.

2. Asegúrate de tener instalado **cert-manager Operator for Red Hat OpenShift**.

   > **Nota:** No es necesario crear manualmente los namespaces `cert-manager-operator` ni `cert-manager`; OperatorHub crea el primero al instalar el operador, y el propio operador crea el segundo al arrancar.

3. Instala **Red Hat OpenShift Service Mesh 3** (en `openshift-operators`).

4. Instala **Red Hat Connectivity Link** (configurado para gestionar `rhcl-system`).

*Verificación antes de continuar:*

```bash
oc get pods -n cert-manager
```

Los tres pods (`cert-manager`, `cert-manager-cainjector` y `cert-manager-webhook`) deben aparecer en estado `1/1 Running`.

### **Paso 3: Configurar los Emisores de Certificados (`cert-manager`) e `IstioCSR`**

> **Nota:** El `Certificate` de la CA raíz (`rhcl-root-ca`) **debe crearse en el namespace de `cert-manager`** (por defecto `cert-manager`) para que el `ClusterIssuer` pueda leer `rhcl-root-ca-secret` sin desfasarse.

1. Haz clic en **"+" (Import YAML)** y aplica el siguiente manifiesto:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-issuer
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: rhcl-root-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: rhcl-root-ca
  secretName: rhcl-root-ca-secret
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer
    group: cert-manager.io
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: rhcl-ca-issuer
spec:
  ca:
    secretName: rhcl-root-ca-secret
```

2. Despliega el recurso `IstioCSR` apuntando al emisor `rhcl-ca-issuer`:

```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: IstioCSR
metadata:
  name: default
  namespace: istio-csr
spec:
  istioCSRConfig:
    certManager:
      issuerRef:
        group: cert-manager.io
        kind: ClusterIssuer
        name: rhcl-ca-issuer
    istio:
      namespace: istio-system
      revisions:
        - default
    istiodTLSConfig:
      certificateDuration: 1h0m0s
      certificateRenewBefore: 30m0s
      maxCertificateDuration: 1h0m0s
      privateKeyAlgorithm: ECDSA
      privateKeySize: 256
      trustDomain: cluster.local
    logFormat: text
    logLevel: 1
```

### **Paso 4: Desplegar `IstioCNI`, el Plano de Control de Istio y Kuadrant**

1. Despliega **`IstioCNI`** (obligatorio en OpenShift para que Multus cree el `NetworkAttachmentDefinition` `default/istio-cni`):

```yaml
apiVersion: sailoperator.io/v1
kind: IstioCNI
metadata:
  name: default
spec:
  namespace: istio-cni
  profile: openshift
```

2. Despliega el plano de control de **`Istio`**:

```yaml
apiVersion: sailoperator.io/v1
kind: Istio
metadata:
  name: default
spec:
  namespace: istio-system
  updateStrategy:
    inactiveRevisionDeletionGracePeriodSeconds: 30
    type: InPlace
  version: v1.31.1
```

3. Inicializa el objeto de control global de **`Kuadrant`** en `rhcl-system`:

```yaml
apiVersion: kuadrant.io/v1beta1
kind: Kuadrant
metadata:
  name: kuadrant
  namespace: rhcl-system
spec: {}
```

*Verificación antes de continuar:*

```bash
oc get istiocni,istio -A
oc get network-attachment-definitions -n default
```

Debes ver `istio-cni` listado en `default` y `istiod` en `1/1 Running`.

### **Paso 5: Desplegar la Aplicación `httpbin` (Adaptada para OpenShift)**

Aplica el siguiente manifiesto usando `go-httpbin:2.26.0` (imagen nativa *non-root* en puerto `8080`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpbin
  namespace: httpbin-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: httpbin
  template:
    metadata:
      labels:
        app: httpbin
    spec:
      containers:
        - name: httpbin
          image: docker.io/mccutchen/go-httpbin:2.26.0
          ports:
            - containerPort: 8080
              protocol: TCP
          imagePullPolicy: IfNotPresent
---
apiVersion: v1
kind: Service
metadata:
  name: httpbin
  namespace: httpbin-demo
spec:
  ports:
    - name: http
      port: 80
      targetPort: 8080
  selector:
    app: httpbin
```

*Verificación:* `oc get pods -n httpbin-demo` debe mostrar `2/2 Running`.

### **Paso 6: Generar el Certificado TLS para el Ingress**

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: httpbin-tls-cert
  namespace: ingress-gateway
spec:
  secretName: httpbin-tls-cert
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer
    group: cert-manager.io
  dnsNames:
    - "httpbin.apps.spena-ocp.undani.com"
```

### **Paso 7: Crear el Recurso `Gateway` (HTTP/HTTPS)**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public-gateway
  namespace: ingress-gateway
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
    - name: https
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - name: httpbin-tls-cert
      allowedRoutes:
        namespaces:
          from: All
```

### **Paso 8: Exponer mediante OpenShift `Route` (TLS Passthrough)**

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: httpbin-route-ext
  namespace: ingress-gateway
spec:
  host: "httpbin.apps.spena-ocp.undani.com"
  to:
    kind: Service
    name: public-gateway-istio
    weight: 100
  port:
    targetPort: https
  tls:
    termination: passthrough
    insecureEdgePolicy: Redirect
```

### **Paso 9: Enrutar la Aplicación con `HTTPRoute`**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: httpbin-route
  namespace: httpbin-demo
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: public-gateway
      namespace: ingress-gateway
  hostnames:
    - "httpbin.apps.spena-ocp.undani.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - group: ""
          kind: Service
          name: httpbin
          port: 80
```

### **Paso 10: Aplicar la Política de Rate Limiting (Kuadrant v1 / CEL)**

```yaml
apiVersion: kuadrant.io/v1
kind: RateLimitPolicy
metadata:
  name: httpbin-ratelimit
  namespace: httpbin-demo
spec:
  targetRef:
    group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: httpbin-route
  limits:
    "to-many-requests":
      rates:
        - limit: 5
          window: 10s
      when:
        - predicate: request.method == 'GET'
```

### **Paso 11: Validación y Demostración**

```powershell
for ($i=1; $i -le 8; $i++) {
    $res = Invoke-WebRequest -Uri "https://httpbin.apps.spena-ocp.undani.com/get" -SkipCertificateCheck -UseBasicParsing
    Write-Output "Peticion $i -> Codigo: $($res.StatusCode)"
}
```

* **Resultado esperado:** Peticiones 1 a 5 responden `200 OK`; peticiones 6 a 8 responden `429 Too Many Requests`.
