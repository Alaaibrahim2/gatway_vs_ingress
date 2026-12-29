# Kubernetes Gateway API
### Modern Traffic Routing in Kubernetes

## 1. Ingress vs Gateway API

**Ingress** is the traditional Kubernetes API for exposing applications externally.

**Ingress Flow:**
`User → HTTP/HTTPS → Ingress Resource → Ingress Controller → Service → Pod`

**Ingress Limitations:**
- Supports HTTP/HTTPS routing only.
- Advanced routing often depends on vendor-specific annotations (NGINX, Kong, Traefik).
- Limited native support for traffic splitting and request manipulation.
- Infrastructure and application teams often share the same configuration.

**Gateway API** is the modern, extensible alternative that provides standardized routing, advanced traffic management, and separation of responsibilities.

## 2. Gateway API Architecture

| Component | Responsibility | Managed By |
|---|---|---|
| GatewayClass | Defines the controller implementation (NGINX, Istio, Kong) | Platform Team |
| Gateway | Defines listeners, ports, protocols, and accepted routes | Infrastructure Team |
| Routes | Define traffic-matching and forwarding rules | Application Team |

**Traffic Flow:**

`User → Gateway → HTTPRoute / TCPRoute → Service → Pod`

**Main Route Types:**
- HTTPRoute: HTTP routing and advanced matching.
- GRPCRoute: gRPC traffic.
- TCPRoute: TCP traffic.
- UDPRoute: UDP traffic.
- TLSRoute: TLS traffic.

*Protocol support depends on the Gateway controller implementation.*

## 3. Why Gateway API?

| Feature | Ingress | Gateway API |
|---|---|---|
| HTTP/HTTPS | Yes | Yes |
| TCP/UDP | No native support | Supported by relevant route types |
| Header/Method Routing | Limited / extensions | Native HTTPRoute rules |
| Traffic Splitting | Vendor-specific | Native weighted routing |
| Team Separation | Limited | Built-in ownership model |
| Standardization | Annotation-dependent | Standard API |

## 4. Real-World Scenarios

**1. Canary Deployment**
- 90% traffic → Backend v1
- 10% traffic → Backend v2
- Implemented using weighted `backendRefs` in HTTPRoute.

**2. Multi-Protocol Applications**
- Frontend → HTTP
- Microservice → gRPC
- Database → TCP
- DNS / other services → UDP

**3. Team Separation**
- Platform Team manages GatewayClass and Gateway.
- Application Teams manage their own Routes.

**4. Vendor Portability**
Standardized API resources reduce controller-specific configuration, although implementation-specific differences may remain.

## 5. NGINX Gateway Fabric – Practical Demo

**Step 1 – Install Gateway API CRDs**
```bash
kubectl kustomize "https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/standard?ref=v1.5.1" | kubectl apply -f -
```

**Step 2 – Deploy NGINX Gateway Fabric**
```bash
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v1.6.1/deploy/crds.yaml

kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v1.6.1/deploy/nodeport/deploy.yaml
```

**Step 3 – Expose Gateway Service**
```bash
kubectl get svc -n nginx-gateway
```
Expected:
```text
80:30080/TCP
443:30081/TCP
```

**Step 4 – Create GatewayClass and Gateway**

GatewayClass identifies the NGINX controller; Gateway defines an HTTP listener on port 80.

**Step 5 – Deploy Frontend Application**
- Create frontend Pod (containerPort: 8080).
- Create frontend Service (port: 80 → targetPort: 8080).

**Step 6 – Create HTTPRoute**
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: frontend-route
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend-svc
          port: 80
```

**Step 7 – Test**
```bash
kubectl get gatewayclass
kubectl get gateway -A
kubectl get httproute -A
curl http://NODE_IP:30080/
```

## 6. Troubleshooting

```bash
kubectl describe gateway nginx-gateway -n nginx-gateway
kubectl describe httproute frontend-route
kubectl logs -n nginx-gateway deployment/nginx-gateway
kubectl get endpoints
```

**Important:** Check Gateway and Route conditions, especially `Accepted` and `Programmed`, and verify that the backend Service has ready endpoints.

---

### Final Takeaway

**GatewayClass → Gateway → Route → Service → Pod**

Gateway API provides a standardized, extensible traffic-management model with advanced routing, multi-protocol support, and clear separation between infrastructure and application teams.
