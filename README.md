# Kubernetes Labs

Coleção de exercícios práticos de Kubernetes, rodados em um cluster real via `kubeadm` (não minikube/kind gerenciado) provisionado localmente com Vagrant/VirtualBox — parte do mesmo ambiente usado nos labs de CI/CD [cicd-devops](https://github.com/jcadeoliveira/cicd-devops) e [cicd-dio](https://github.com/jcadeoliveira/cicd-dio).

Cada pasta é um tópico independente, com os manifests usados no exercício.

## Sumário

- [RBAC](#rbac)
- [Network Policies](#network-policies)
- [Autoscaling (HPA / VPA / Goldilocks)](#autoscaling-hpa--vpa--goldilocks)
- [Blue-Green e Canary](#blue-green-e-canary)
- [StatefulSet](#statefulset)
- [DaemonSet](#daemonset)
- [Storage (PV/PVC estático, dinâmico e reclaim policy)](#storage)
- [NFS](#nfs)
- [Ingress com TLS](#ingress-com-tls)
- [Services (headless, LoadBalancer, ExternalName)](#services)
- [MetalLB](#metallb)
- [ConfigMaps e Secrets](#configmaps-e-secrets)
- [Probes (liveness/readiness)](#probes)
- [PodDisruptionBudget](#poddisruptionbudget)
- [OOM e resource limits](#oom-e-resource-limits)
- [Jobs](#jobs)
- [Scheduling (affinity)](#scheduling)
- [Troubleshooting (CrashLoopBackOff / ImagePullBackOff)](#troubleshooting)
- [Cluster kind](#cluster-kind)

---

### RBAC
`rbac/`, `rbca_2/`

Dois exercícios de controle de acesso: em `rbac/`, emissão de um certificado de cliente via `CertificateSigningRequest` para um usuário fictício "estagiário" (`csr.yaml`), com uma `ClusterRole` restrita e um pod (`pod-debug.yaml`) para validar na prática o que esse usuário consegue e não consegue fazer. Em `rbca_2/`, a variante mais comum em produção: `ServiceAccount` + `Role` + `RoleBinding` escopados a um namespace, testados a partir de dentro de um pod (`teste_dentro_pod.txt` documenta o resultado).

> Removidos deste repositório por segurança: as chaves privadas (`.key`) geradas durante o exercício. Os certificados públicos e CSRs foram mantidos.

### Network Policies
`network-policies/`

Isolamento de tráfego entre três camadas (`frontend`, `backend`, `database`), cada uma com seu próprio manifest de `Deployment`, mais um `netpol.yaml` central definindo quem pode falar com quem — o exercício clássico de "banco de dados só aceita conexão do backend, nunca do frontend direto".

### Autoscaling (HPA / VPA / Goldilocks)
`autoscaling/hpa/`, `autoscaling/vpa/`, `goldilocks/`

- `hpa/deploy.yaml`: `HorizontalPodAutoscaler` escalando por utilização de CPU (60% de target, 1–100 réplicas), com `behavior.scaleDown.stabilizationWindowSeconds` configurado para evitar scale-down agressivo.
- `vpa/vpa.yaml`: mesmo conceito, mas ajustando *requests/limits* verticalmente em vez do número de réplicas.
- `goldilocks/values.yaml`: values do Helm chart do [Goldilocks](https://github.com/FairwindsOps/goldilocks) (Fairwinds), ferramenta que recomenda valores de request/limit observando o uso real dos pods.

### Blue-Green e Canary
`blue-green/`, `canary/`

Duas Deployments idênticas em estrutura (`nginx-blue` e `nginx-green`, imagens diferentes pra ficar visualmente óbvio qual versão está ativa) e um `Service` cujo `selector` é trocado entre as duas — a técnica mais simples de deploy sem downtime, sem depender de nenhum controller externo (Argo Rollouts, Flagger etc.).

### StatefulSet
`statefulset/`

Exercício de identidade estável de pod (nome/DNS previsível, volume dedicado por réplica) — o que diferencia um `StatefulSet` de um `Deployment` comum.

### DaemonSet
`daemonset/`

Um pod por node do cluster — o padrão usado por agentes de monitoramento/log (Fluentd, node-exporter, etc.).

### Storage
`storage/static/`, `storage/dynamic/`, `storage/reclaim/`, `storage/projected/`

Quatro variações de provisionamento de volume:
- **static**: `PersistentVolume` criado manualmente, depois vinculado por um `PersistentVolumeClaim`.
- **dynamic**: provisionamento automático via `StorageClass`.
- **reclaim**: testando o comportamento de `reclaimPolicy` (o que acontece com os dados depois que o PVC é deletado).
- **projected**: volume combinando múltiplas fontes (ex: ConfigMap + Secret) num único mount point.

### NFS
`NFS/`

`PersistentVolume`/`PersistentVolumeClaim` usando um servidor NFS externo como backend de storage — cenário comum quando o cluster não tem um provisionador de storage nativo da nuvem.

### Ingress com TLS
`ingress/`

Roteamento HTTP por hostname/path com terminação TLS no próprio Ingress Controller (`tls.crt` incluído; a chave privada correspondente foi omitida deste repositório por segurança).

### Services
`services/`

Os quatro tipos de Service lado a lado: `ClusterIP` (implícito/padrão), `LoadBalancer`, `Headless` (`clusterIP: None`, usado para descoberta direta de pod via DNS) e `ExternalName` (alias DNS para um serviço fora do cluster).

### MetalLB
`metallb/`

Configuração própria do [MetalLB](https://metallb.io/) (`IPAddressPool` + `L2Advertisement`) apontando para uma faixa de IPs da rede privada do cluster (`172.89.0.240–250`) — necessário porque, sem um provedor de nuvem, `type: LoadBalancer` nunca sai do estado `<pending>` num cluster bare-metal/kubeadm.

### ConfigMaps e Secrets
`configmap_secrets/`

Injeção de configuração e dados sensíveis em pods, e a diferença prática entre os dois objetos.

### Probes
`probes/`

`readinessProbe` e `livenessProbe` via HTTP GET — a diferença entre "o pod não está pronto pra receber tráfego" e "o pod está quebrado e precisa ser reiniciado".

### PodDisruptionBudget
`pdb/`

`maxUnavailable: 0` — garante que operações voluntárias (drain de node, rolling update) não derrubem os últimos pods de um workload.

### OOM e resource limits
`oom/`

Deployment com uma imagem que aloca memória de propósito (`ALLOC_HEAP_MB`), usada para observar na prática o pod sendo `OOMKilled` quando o consumo excede o `limits.memory` definido.

### Jobs
`job/`

Execução de tarefa até completar (não um pod de vida longa) — dois exemplos (`job.yaml`, `job0.yaml`).

### Scheduling
`scheduling/`

Node affinity/anti-affinity aplicada a um cenário de três camadas (`frontend`/`backend`/`database`) — controlando em quais nodes cada workload pode (ou não pode) ser agendado.

### Troubleshooting
`troubleshooting/`

Dois cenários de falha propositalmente reproduzidos, usados pra praticar diagnóstico:
- `crashloopbackoff.yaml`: container roda um comando que falha imediatamente (`ls` num caminho inexistente), gerando `CrashLoopBackOff`.
- `imagepullbackoff.yaml`: base para reproduzir falha de pull de imagem (tag/nome inválido).

### Cluster kind
`cluster-kind/`

Configuração de topologia (`config.yaml`) para subir um cluster [kind](https://kind.sigs.k8s.io/) (Kubernetes-in-Docker) — útil para testar manifests rapidamente sem depender do cluster `kubeadm` completo.

> O kubeconfig gerado por esse cluster (`config`) foi omitido deste repositório por conter uma chave privada de acesso.

---

## Nota sobre o que não está aqui

Por segurança, este repositório **não inclui**: chaves privadas (`tls.key`, `estagiario.key`), kubeconfigs com credenciais embutidas, e os diretórios de dependências de terceiros que foram clonados localmente só para instalar CRDs/controllers (ex: código-fonte completo do [kubernetes/autoscaler](https://github.com/kubernetes/autoscaler)) — esses não são trabalho autoral, então não fazem parte do portfólio.
