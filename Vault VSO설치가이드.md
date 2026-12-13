# VSO 2.0.0 폐쇄망 설치 가이드

### 사전 필수 방화벽(통신 구간)

| 출발지 (Source)                       | 목적지 (Destination)                  | 포트 / 프로토콜      | 용도                                      |
| :------------------------------------ | :------------------------------------ | :------------------- | :---------------------------------------- |
| Kubernetes 워커 노드 (VSO Pod)        | Vault LB                             | `TCP 443` (HTTPS)  | VSO 인증 요청 및 시크릿 조회              |
| Vault 서버 (Active/Standby 전체 노드) | Kubernetes API 서버 (또는 API VIP/LB) | `TCP 6443` (HTTPS) | Kubernetes Auth `TokenReview` 토큰 검증 |

### 1. 이미지 적재 (내부 레지스트리)

1. 이미지 로드

   ```bash
   docker load -i images/vault-secrets-operator-2.0.0-amd64.tar
   ```
2. 내부 레지스트리 태깅

   ```bash
   docker tag hashicorp/vault-secrets-operator:2.0.0 <INTERNAL_REGISTRY>/hashicorp/vault-secrets-operator:2.0.0
   ```
3. 내부 레지스트리 푸시

   ```bash
   docker push <INTERNAL_REGISTRY>/hashicorp/vault-secrets-operator:2.0.0
   ```

- `vso-values.yaml`의 `<INTERNAL_REGISTRY>` 수정 (인증 필요 시 `imagePullSecrets` 추가)

### 2. VSO Helm 설치

1. Helm 차트 설치

   ```bash
   helm upgrade --install vault-secrets-operator ./chart/vault-secrets-operator-2.0.0.tgz \
     --namespace vault-secrets-operator-system --create-namespace \
     -f ./vso-values.yaml \
     --wait --timeout 5m
   ```
2. Pod 기동 확인

   ```bash
   kubectl -n vault-secrets-operator-system get pods
   ```

### 3. RBAC 생성

1. Namespace 및 ServiceAccount 생성 (Namespace가 이미 존재하면 `ServiceAccount`만 적용)

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: v1
   kind: Namespace
   metadata:
     name: <APP_NAMESPACE>
   ---
   apiVersion: v1
   kind: ServiceAccount
   metadata:
     name: vault-auth
     namespace: <APP_NAMESPACE>
   EOF
   ```
2. `TokenReview` ClusterRole 및 ClusterRoleBinding 생성

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRole
   metadata:
     name: vault-token-review
   rules:
     - apiGroups: [authentication.k8s.io]
       resources: [tokenreviews]
       verbs: [create]
   ---
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRoleBinding
   metadata:
     name: vault-token-review
   roleRef:
     apiGroup: rbac.authorization.k8s.io
     kind: ClusterRole
     name: vault-token-review
   subjects:
     - kind: ServiceAccount
       name: vault-auth
       namespace: <APP_NAMESPACE>
   EOF
   ```

### 4. Vault 설정

1. Vault 로그인

   ```bash
   export VAULT_ADDR='https://<VAULT ADDR>:8200'
   export VAULT_NAMESPACE='<VAULT_NAMESPACE>'
   # export VAULT_CACERT='./customer-root-ca.crt'   # 사설 CA 사용 시
   vault login
   ```
2. KV v2 엔진 활성화

   ```bash
   vault secrets enable -path=secret -version=2 kv
   ```
3. KV 시크릿 저장

   ```bash
   vault kv put -mount=secret -cas=0 shared/harbor-registry \
     registry='<HARBOR_HOST>' \
     username='<HARBOR_ROBOT_USER>' \
     password='<HARBOR_ROBOT_PASSWORD>'
   ```
4. Kubernetes CA 인증서 추출

   ```bash
   kubectl -n '<APP_NAMESPACE>' get configmap kube-root-ca.crt \
     -o jsonpath='{.data.ca\.crt}' > kubernetes-ca.crt
   ```
5. Kubernetes Auth 활성화

   ```bash
   vault auth enable kubernetes
   ```
6. Kubernetes Auth 설정

   ```bash
   vault write 'auth/kubernetes/config' \
     kubernetes_host='<K8S_API_URL>' \
     kubernetes_ca_cert=@kubernetes-ca.crt \
     disable_local_ca_jwt=true \
     token_reviewer_jwt=''
   ```
7. Policy 생성 (`instantUpdates`용 이벤트 구독 권한 포함)

   ```bash
   vault policy write harbor-registry-read - <<'HCL'
   path "secret/data/shared/harbor-registry" {
     capabilities = ["read", "list", "subscribe"]
     subscribe_event_types = ["kv*"]
   }

   path "sys/events/subscribe/kv*" {
     capabilities = ["read"]
   }
   HCL
   ```
8. Role 생성

   ```bash
   vault write 'auth/kubernetes/role/harbor-registry' \
     bound_service_account_names=vault-auth \
     bound_service_account_namespaces='<APP_NAMESPACE>' \
     alias_name_source=<serviceaccount_name> \
     token_policies=harbor-registry-read \
     token_ttl=1h \
     token_max_ttl=4h
   ```

### 5. 사설 CA Secret 생성 (Vault가 사설 CA 사용 시만)

```bash
kubectl -n vault-secrets-operator-system create secret generic vault-ca \
  --from-file=ca.crt=./customer-root-ca.crt
```

- 이후 6-1의 `VaultConnection`에서 `caCertSecretRef: vault-ca` 주석 해제

### 6. VSO 연동 리소스 배포 및 확인

1. `VaultConnection` 생성 (`vault-secrets-operator-system`)

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: secrets.hashicorp.com/v1beta1
   kind: VaultConnection
   metadata:
     name: vault-connection
     namespace: vault-secrets-operator-system
   spec:
     address: https://<VAULT ADDR>:8200
     # 공인 CA 인증서면 아래 옵션 불필요.
     # 사설/자체 서명 CA 인증서를 쓰는 경우 5번에서 Secret(키: ca.crt) 생성 후 주석 해제:
     # caCertSecretRef: vault-ca
     # skipTLSVerify: true
   EOF
   ```
   > **주요 옵션 (`VaultConnection.spec`)**
   >
   > | 옵션                |       필수       | 가이드 사용 | 설명                                                                |
   > | :------------------ | :--------------: | :---------: | :------------------------------------------------------------------ |
   > | `address`         |        O        |      O      | 접속할 Vault 서버 주소 (`https://<VAULT ADDR>:8200`)              |
   > | `caCertSecretRef` |        -        |    주석    | 사설 CA 인증서 Secret 이름 (같은 네임스페이스, 키: `ca.crt`)      |
   > | `caCertPath`      |        -        |      -      | VSO 컨테이너 내 CA 파일 경로 (`caCertSecretRef`와 동시 사용 불가) |
   > | `skipTLSVerify`   | *(기본 false)* |    주석    | TLS 인증서 검증 건너뛰기 (`true`는 테스트 전용)                   |
   > | `tlsServerName`   |        -        |      -      | TLS SNI 호스트명 지정 (IP 접속 시 인증서 SAN 도메인 매칭용)         |
   > | `timeout`         |        -        |      -      | Vault API 요청 타임아웃 (예: `30s`)                               |
   > | `headers`         |        -        |      -      | 모든 Vault 요청에 추가할 커스텀 HTTP 헤더                           |
   >
2. `VaultAuth` 생성

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: secrets.hashicorp.com/v1beta1
   kind: VaultAuth
   metadata:
     name: harbor-registry
     namespace: <APP_NAMESPACE>
   spec:
     vaultConnectionRef: vault-secrets-operator-system/vault-connection
     namespace: <VAULT_NAMESPACE>
     method: kubernetes
     mount: kubernetes
     allowedNamespaces:
       - '*'
     kubernetes:
       role: harbor-registry
       serviceAccount: vault-auth
   EOF
   ```
   > **주요 옵션 (`VaultAuth.spec`)**
   >
   > | 옵션                                      | 필수 | 가이드 사용 | 설명                                                                             |
   > | :---------------------------------------- | :--: | :---------: | :------------------------------------------------------------------------------- |
   > | `vaultConnectionRef`                    |  -  |      O      | 참조할 `VaultConnection` (`<ns>/<name>` 교차 참조 가능, 생략 시 `default`) |
   > | `namespace`                             |  -  |      O      | Vault Enterprise 네임스페이스 (루트 사용 시 생략)                                |
   > | `method`                                |  -  |      O      | 인증 방식 (`kubernetes`, `jwt`, `appRole`, `aws`, `gcp`)               |
   > | `mount`                                 |  -  |      O      | Vault Auth 마운트 경로 (예: `kubernetes`)                                      |
   > | `allowedNamespaces`                     |  -  |      O      | 이 `VaultAuth`를 참조할 수 있는 K8s 네임스페이스 목록 (`['*']`는 전체 허용)  |
   > | `kubernetes.role`                       |  -  |      O      | Vault Kubernetes Auth Role 이름                                                  |
   > | `kubernetes.serviceAccount`             |  -  |      O      | JWT 토큰을 발급받을 K8s ServiceAccount 이름                                      |
   > | `kubernetes.audiences`                  |  -  |      -      | TokenRequest 시 포함할 JWT `aud` 목록                                          |
   > | `kubernetes.tokenExpirationSeconds`     |  -  |      -      | 발급할 단기 SA 토큰 만료 시간(초, 기본 `600`)                                  |
   > | `jwt` / `appRole` / `aws` / `gcp` |  -  |      -      | 각 인증 방식별 세부 설정 (`method`와 일치시켜 사용)                            |
   > | `vaultAuthGlobalRef`                    |  -  |      -      | 공용 `VaultAuthGlobal` 템플릿 참조                                             |
   > | `storageEncryption`                     |  -  |      -      | VSO 클라이언트 캐시 암호화(Vault Transit) 설정                                   |
   > | `headers` / `params`                  |  -  |      -      | 로그인 요청 시 추가 헤더 또는 파라미터                                           |
   >

   > **참고: 여러 네임스페이스 공통 인증 설정 (`VaultAuthGlobal`)**
   >
   > 여러 앱 네임스페이스에서 동일한 Vault 연결·인증 방식을 반복 설정하는 대신, `VaultAuthGlobal`에 공통 설정을 한 번 정의하고 각 네임스페이스의 `VaultAuth`에서 `vaultAuthGlobalRef`로 상속받아 `role` 등 차이 나는 값만 지정할 수도 있습니다. (`vault-auth` ServiceAccount는 각 `<APP_NAMESPACE>`에 존재해야 하며, `VaultStaticSecret`은 동일하게 `VaultAuth`를 참조합니다.)
   >
   > 1. 공용 `VaultAuthGlobal` 생성 (`vault-secrets-operator-system`)
   >
   >    ```bash
   >    kubectl apply -f - <<'EOF'
   >    apiVersion: secrets.hashicorp.com/v1beta1
   >    kind: VaultAuthGlobal
   >    metadata:
   >      name: global-k8s-auth
   >      namespace: vault-secrets-operator-system
   >    spec:
   >      vaultConnectionRef: vault-secrets-operator-system/vault-connection
   >      defaultAuthMethod: kubernetes
   >      defaultMount: kubernetes
   >      defaultVaultNamespace: <VAULT_NAMESPACE>
   >      allowedNamespaces:
   >        - '*'
   >      kubernetes:
   >        serviceAccount: vault-auth
   >    EOF
   >    ```
   > 2. 각 앱 네임스페이스의 `VaultAuth`에서 참조
   >
   >    ```bash
   >    kubectl apply -f - <<'EOF'
   >    apiVersion: secrets.hashicorp.com/v1beta1
   >    kind: VaultAuth
   >    metadata:
   >      name: harbor-registry
   >      namespace: <APP_NAMESPACE>
   >    spec:
   >      vaultAuthGlobalRef:
   >        name: global-k8s-auth
   >        namespace: vault-secrets-operator-system
   >      kubernetes:
   >        role: harbor-registry
   >    EOF
   >    ```
   >
3. `VaultStaticSecret` 생성

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: secrets.hashicorp.com/v1beta1
   kind: VaultStaticSecret
   metadata:
     name: harbor-registry
     namespace: <APP_NAMESPACE>
   spec:
     vaultAuthRef: harbor-registry
     namespace: <VAULT_NAMESPACE>
     type: kv-v2
     mount: secret
     path: shared/harbor-registry
     refreshAfter: 1h
     syncConfig:
       instantUpdates: true
     destination:
       create: true
       name: regcred
       type: kubernetes.io/dockerconfigjson
       transformation:
         excludeRaw: true
         excludes:
           - '.*'
         templates:
           .dockerconfigjson:
             text: |
               {{- $registry := get .Secrets "registry" -}}
               {{- $username := get .Secrets "username" -}}
               {{- $password := get .Secrets "password" -}}
               {{- $auth := printf "%s:%s" $username $password | b64enc -}}
               {{- dict "auths" (dict $registry (dict "username" $username "password" $password "auth" $auth)) | mustToJson -}}
   EOF
   ```
   > **주요 옵션 (`VaultStaticSecret.spec`)**
   >
   > | 옵션                                     |       필수       | 가이드 사용 | 설명                                                                                               |
   > | :--------------------------------------- | :--------------: | :---------: | :------------------------------------------------------------------------------------------------- |
   > | `vaultAuthRef`                         |        -        |      O      | 참조할 `VaultAuth` (`<ns>/<name>` 가능, 생략 시 `default`)                                   |
   > | `namespace`                            |        -        |      O      | Vault 시크릿 엔진의 Enterprise 네임스페이스 (생략 시 `VaultAuth` 상속)                           |
   > | `type`                                 |        O        |      O      | KV 엔진 타입 (`kv-v1` 또는 `kv-v2`)                                                            |
   > | `mount`                                |        O        |      O      | KV 엔진 마운트 경로 (예: `secret`, `kv`)                                                       |
   > | `path`                                 |        O        |      O      | 시크릿 경로 (`kv-v2`의 `data/`는 제외하고 입력)                                                |
   > | `refreshAfter`                         |        -        |      O      | Vault 재조회 및 동기화 주기 (예: `30s`, `5m`, `1h`)                                          |
   > | `version`                              |        -        |      -      | `kv-v2`에서 고정 조회할 특정 시크릿 버전 (미지정 시 최신 버전)                                   |
   > | `hmacSecretData`                       | *(기본 true)* |      -      | 변경 감지를 위해 시크릿 데이터 HMAC 해시 저장 여부                                                 |
   > | `rolloutRestartTargets`                |        -        |      -      | 시크릿 변경 시 자동 재시작할 워크로드(`Deployment`/`StatefulSet`/`DaemonSet`) 지정           |
   > | `syncConfig.instantUpdates`            |        -        |      O      | Vault Events 기반 즉시 동기화 활성화 (Vault Enterprise 기능, WebSocket 및 `subscribe` 권한 필요) |
   > | `destination.create`                   |        -        |      O      | 대상 K8s Secret이 없을 때 자동 생성 여부                                                           |
   > | `destination.name`                     |        O        |      O      | 생성/갱신할 K8s Secret 이름 (예: `regcred`)                                                      |
   > | `destination.type`                     |        -        |      O      | K8s Secret 타입 (`Opaque`, `kubernetes.io/dockerconfigjson`, `kubernetes.io/tls` 등)         |
   > | `destination.overwrite`                | *(기본 false)* |      -      | 기존에 수동 생성된 Secret이 있을 때 VSO가 덮어쓸지 여부                                            |
   > | `destination.labels` / `annotations` |        -        |      -      | 생성되는 K8s Secret에 붙일 라벨·어노테이션                                                        |
   > | `destination.transformation`           |        -        |      O      | 원본 키 필터링(`excludeRaw`, `excludes`, `includes`) 및 Go 템플릿(`templates`) 변환        |
   >
4. `VaultConnection` 상태 확인

   ```bash
   kubectl -n vault-secrets-operator-system get vaultconnection
   ```
5. `VaultAuth`, `VaultStaticSecret` 상태 확인

   ```bash
   kubectl -n '<APP_NAMESPACE>' get vaultauth,vaultstaticsecret
   ```
6. 동기화된 Secret 확인

   ```bash
   kubectl -n '<APP_NAMESPACE>' get secret regcred
   ```
