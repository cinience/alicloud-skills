# 杭州 Region ACS Agent Sandbox 从零实施、验收与完整释放手册

> 适用范围：在华东 1（杭州）`cn-hangzhou` 从零创建专有网络、双可用区交换机和 ACS 集群，开通 Agent Sandbox，发布一个 `code-interpreter` Sandbox，可选择挂载 OSS 或 NAS，完成 E2B 代码/文件/命令及存储功能验收，最后按依赖顺序释放全部专用资源。
>
> 文档基线：2026-08-11。执行前必须由 Codex 重新打开本文末尾的官方来源，核对地域、组件版本、API 字段和计费规则。

## 1. 执行原则与最终交付物

整套实施由 Codex 调用以下能力完成：

| 阶段 | Codex 使用的 skill | 作用 |
|---|---|---|
| VPC 与交换机 | `$aliyun-vpc-manage` | 查询可用区，创建、查询和删除 VPC/VSwitch |
| ACS 集群 | `$alicloud-acs-cluster` | OpenAPI 创建/查询集群、获取临时 KubeConfig、盘点关联资源、关闭删除保护、删除集群 |
| Agent Sandbox | `$alicloud-acs-agent-sandbox` | 安装前检查、SandboxSet、Sandbox、E2B 验收、巡检和清理 |
| OSS（可选） | `$aliyun-oss-ossutil` | 创建/检查杭州 Bucket 前缀及释放前对象盘点；Sandbox 内不使用长期 AK |
| 控制台一次性开通 | `$agent-browser` | 在已登录的阿里云控制台中开通服务、接受协议、授权 RAM 角色、安装动态版本组件 |

所有非敏感证据统一保存到：

```text
output/acs-agent-sandbox-cn-hangzhou/
├── 00-preflight/
├── 10-network/
├── 20-cluster/
├── 30-agent-sandbox/
├── 40-acceptance/
├── 50-storage/
└── 90-teardown/
```

KubeConfig、AccessKey、Sandbox Admin API Key、证书私钥和 E2B API Key 不属于验收证据，禁止复制到 Markdown、终端日志或 Git。

## 2. 硬前置条件与停止条件

### 2.1 账号与工具

- 阿里云账号已完成实名认证并开通按量付费。
- 执行身份具有 VPC、ECS `DescribeZones`、CS/ACS、RAM 服务角色、ALB、EIP、NAT 和相关组件所需权限。
- AccessKey 或 STS 凭证只通过环境变量或标准凭证文件提供给 SDK；不要把值发给 Codex。
- 本机安装 Python 3.10+、`kubectl`、`jq`。
- 完整公网 E2B 验收必须准备一个权威 DNS 委派正确、已完成中国大陆 ICP 备案的域名，以及覆盖 `*.${SANDBOX_DOMAIN}` 的证书方案。仅能修改解析记录不代表域名满足备案门槛；大陆公网 ALB 可能先短暂可用，随后被延迟检查拦截为 HTTP 403 或 TLS reset。
- 没有合规公网域名时，仍可通过 `kubectl port-forward service/sandbox-manager 7788:7788` 和 OpenKruise customized E2B private protocol 完成代码、文件、命令、OSS、NAS 全功能验收；此结果不能代替公网 HTTPS/ICP 验收。
- 在创建任何专用网络资源前，由主账号或具有 RAM 管理权限的身份完成一次性服务角色授权：
  - `AliyunCSManagedCsiPluginRole` 绑定同名 `Policy`；
  - `AliyunCSManagedCsiProvisionerRole` 绑定同名 `Policy`；
  - 本次还需提前授权 `AliyunCSManagedAgentSandboxRole`。
- 仅有 CS/ACS 权限的 RAM 子用户无法代替主账号创建上述服务角色。若执行身份连 `ram:GetRole` 都无权限，必须由主账号或 RAM 管理员通过官方授权页完成。

### 2.2 必须暂停并让用户确认的动作

Codex 在以下步骤只给出变更摘要和预计影响，获得用户明确确认后才继续：

1. 创建 VPC、VSwitch、ACS 集群、EIP、CLB、NAT/SNAT、ALB 等计费资源。
2. 接受 Agent Sandbox 公测服务协议和创建 `AliyunCSManagedAgentSandboxRole`。
3. 暴露公网 API Server 或公网 ALB。
4. 关闭集群删除保护。
5. 删除 Sandbox、ALB、集群、VSwitch 和 VPC。
6. 创建或删除 OSS Bucket、NAS 文件系统、NAS 挂载点、RAM 角色或 Agent Identity 授权对象。

以下任一情况立即停止，不继续叠加变更：

- CIDR 与现有 VPC、CEN/VPN、IDC 或其他 Kubernetes 集群重叠。
- 无法确认两个可用区当前支持 ACS 算力。
- 集群或组件版本低于 Agent Sandbox 官方要求。
- 控制器、manager、Ingress 或 Sandbox 持续不 Ready。
- 待删除资源的归属不明确，或资源清单中出现非本次实施创建的对象。

## 3. 规划参数

本手册使用以下默认规划，执行时允许 Codex根据现网冲突调整，但必须在创建前记录最终值：

| 参数 | 默认值 | 说明 |
|---|---|---|
| Region | `cn-hangzhou` | 华东 1（杭州） |
| VPC CIDR | `192.168.240.0/20` | 本次实测在账号已有 `10.0.0.0/8` 时采用的非重叠回退；仍须按现网检查 |
| VSwitch A | `192.168.240.0/24` | 动态选择一个 ACS 可用区 |
| VSwitch B | `192.168.241.0/24` | 选择不同可用区 |
| Service CIDR | `172.21.0.0/20` | 创建后不可修改，不得与 VPC/VSwitch 重叠 |
| 集群类型 | `ManagedKubernetes` | ACS 官方固定组合 |
| Profile | `Acs` | ACS 官方固定组合 |
| 集群规格 | `ack.pro.small` | ACS 官方固定组合 |
| API Server | 公网临时开放 | Codex 在 VPC 外执行时需要；验收后随集群释放 |
| SNAT | 开启 | 用于拉取公网镜像及访问外部依赖 |
| 安全组 | 企业安全组 | 满足 Agent Sandbox 扩展和隔离规划 |
| SandboxSet 副本 | `1` | 最小成本验收；分配时可能触发补池 |
| Sandbox 规格 | `1 vCPU / 1 GiB / 30 GiB 临时盘` | 官方测试示例规格 |
| 存储后端 | `none`、`oss` 或 `nas` | 验收挂载能力时选择其一；需要证明两种能力时分别执行 |
| Sandbox 挂载点 | `/mnt/oss` 或 `/mnt/shared` | 必须是镜像中的空目录 |

建议命名：

```bash
export ACS_DEMO_REGION="cn-hangzhou"
export ACS_DEMO_PREFIX="codex-acs-sandbox"
export ACS_DEMO_VPC_CIDR="192.168.240.0/20"
export ACS_DEMO_VSW_A_CIDR="192.168.240.0/24"
export ACS_DEMO_VSW_B_CIDR="192.168.241.0/24"
export ACS_DEMO_SERVICE_CIDR="172.21.0.0/20"
```

不要在这里设置 AccessKey 或 E2B API Key；由用户在受保护的终端会话中设置。

## 4. 阶段 0：预检与证据目录

给 Codex 的建议请求：

> 使用 `$aliyun-vpc-manage`、`$alicloud-acs-cluster` 和 `$alicloud-acs-agent-sandbox`，仅执行只读预检。确认杭州地域、SDK、身份、现有 VPC CIDR 冲突、可用区和当前计费风险，把脱敏结果保存到 `output/acs-agent-sandbox-cn-hangzhou/00-preflight/`，不要创建资源。

Codex 执行：

```bash
mkdir -p output/acs-agent-sandbox-cn-hangzhou/{00-preflight,10-network,20-cluster,30-agent-sandbox,40-acceptance,50-storage,90-teardown}

python3 -m pip install \
  "alibabacloud-vpc20160428" \
  "alibabacloud-ecs20140526" \
  "alibabacloud-cs20151215==7.0.4" \
  "alibabacloud-tea-openapi"

python3 skills/network/vpc/aliyun-vpc-manage/scripts/list_vpcs.py \
  --region "$ACS_DEMO_REGION" --json \
  --output output/acs-agent-sandbox-cn-hangzhou/00-preflight/existing-vpcs.json

python3 skills/network/vpc/aliyun-vpc-manage/scripts/describe_zones.py \
  --region "$ACS_DEMO_REGION" --json \
  --output output/acs-agent-sandbox-cn-hangzhou/00-preflight/zones.json
```

预检验收：

- `cn-hangzhou` 在 ACS 开服地域列表中。
- 最终选择的 `ACS_DEMO_VPC_CIDR`、两个 VSwitch CIDR 和 `172.21.0.0/20` 不与现有网络冲突。若账号已有覆盖 `10.0.0.0/8` 的 VPC，不得继续使用 `10.42.0.0/16` 示例。
- 至少选择两个不同可用区。不要把可用区写死；以执行时结果和 ACS 容量推荐为准。
- 用户已确认将产生 ACS、Agent Sandbox、CLB/EIP、NAT/SNAT、ALB 及监控等按量费用。
- CSI Plugin、CSI Provisioner 和 Agent Sandbox 三个服务角色授权已完成。未完成时不得创建 VPC。

## 5. 阶段 1：创建 VPC 和双可用区交换机

用户确认计费后，Codex 使用 VPC skill 创建资源。以下 `ZONE_A` 和 `ZONE_B` 必须来自预检结果：

```bash
export ACS_DEMO_ZONE_A="<first-selected-zone>"
export ACS_DEMO_ZONE_B="<second-selected-zone>"

python3 skills/network/vpc/aliyun-vpc-manage/scripts/create_vpc.py \
  --region "$ACS_DEMO_REGION" \
  --cidr-block "$ACS_DEMO_VPC_CIDR" \
  --vpc-name "${ACS_DEMO_PREFIX}-vpc" \
  --output output/acs-agent-sandbox-cn-hangzhou/10-network/vpc.json

export ACS_DEMO_VPC_ID="$(jq -er '.VpcId' output/acs-agent-sandbox-cn-hangzhou/10-network/vpc.json)"

python3 skills/network/vpc/aliyun-vpc-manage/scripts/create_vswitch.py \
  --region "$ACS_DEMO_REGION" --vpc-id "$ACS_DEMO_VPC_ID" \
  --zone-id "$ACS_DEMO_ZONE_A" --cidr-block "$ACS_DEMO_VSW_A_CIDR" \
  --vswitch-name "${ACS_DEMO_PREFIX}-vsw-a" \
  --output output/acs-agent-sandbox-cn-hangzhou/10-network/vswitch-a.json

python3 skills/network/vpc/aliyun-vpc-manage/scripts/create_vswitch.py \
  --region "$ACS_DEMO_REGION" --vpc-id "$ACS_DEMO_VPC_ID" \
  --zone-id "$ACS_DEMO_ZONE_B" --cidr-block "$ACS_DEMO_VSW_B_CIDR" \
  --vswitch-name "${ACS_DEMO_PREFIX}-vsw-b" \
  --output output/acs-agent-sandbox-cn-hangzhou/10-network/vswitch-b.json

export ACS_DEMO_VSW_A="$(jq -er '.VSwitchId' output/acs-agent-sandbox-cn-hangzhou/10-network/vswitch-a.json)"
export ACS_DEMO_VSW_B="$(jq -er '.VSwitchId' output/acs-agent-sandbox-cn-hangzhou/10-network/vswitch-b.json)"
```

阶段验收：

- VPC 状态为 `Available`，CIDR 与规划一致。
- 两个 VSwitch 均为 `Available`、属于目标 VPC、位于不同可用区。
- 资源 ID 已写入证据 JSON，未包含凭证。

## 6. 阶段 2：创建并验收 ACS 集群

先做无副作用预览：

```bash
python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py create \
  --region "$ACS_DEMO_REGION" --name "${ACS_DEMO_PREFIX}-cluster" \
  --vpc-id "$ACS_DEMO_VPC_ID" \
  --vswitch-id "$ACS_DEMO_VSW_A" --vswitch-id "$ACS_DEMO_VSW_B" \
  --service-cidr "$ACS_DEMO_SERVICE_CIDR" \
  --snat --public-api --enterprise-security-group --deletion-protection \
  --addon managed-coredns --addon alb-ingress-controller --dry-run \
  --output output/acs-agent-sandbox-cn-hangzhou/20-cluster/create-preview.json
```

注意：`--dry-run` 只在本地渲染请求形状，不调用阿里云，因此不能验证 RAM 服务角色、配额、可用区容量或组件可用性；这些必须在阶段 0 单独验收。

Codex 将预览摘要交给用户确认。确认后移除 `--dry-run`：

```bash
python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py create \
  --region "$ACS_DEMO_REGION" --name "${ACS_DEMO_PREFIX}-cluster" \
  --vpc-id "$ACS_DEMO_VPC_ID" \
  --vswitch-id "$ACS_DEMO_VSW_A" --vswitch-id "$ACS_DEMO_VSW_B" \
  --service-cidr "$ACS_DEMO_SERVICE_CIDR" \
  --snat --public-api --enterprise-security-group --deletion-protection \
  --addon managed-coredns --addon alb-ingress-controller \
  --output output/acs-agent-sandbox-cn-hangzhou/20-cluster/create-result.json

export ACS_DEMO_CLUSTER_ID="$(jq -er '.clusterId' output/acs-agent-sandbox-cn-hangzhou/20-cluster/create-result.json)"
export ACS_DEMO_KUBECONFIG="$(mktemp)"

python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py kubeconfig \
  --region "$ACS_DEMO_REGION" --cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --temporary-minutes 60 \
  --output "$ACS_DEMO_KUBECONFIG"

export KUBECONFIG="$ACS_DEMO_KUBECONFIG"
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

阶段验收：

- OpenAPI 返回集群 ID 和任务 ID，最终 `state=running`。
- `profile=Acs`、VPC/VSwitch、Service CIDR 与预览一致。
- KubeConfig 文件权限为 `0600`，且未被提交或复制进报告。
- API Server 可访问；每个选定可用区对应的虚拟节点 Ready。
- `managed-coredns` 组件存在且 `state=active`，`kube-system/kube-dns` Service 存在；调度、网络和基础系统组件无持续失败。显式传入 addons 创建 ACS 集群时，不得假设 CoreDNS 一定随基线安装。

## 7. 阶段 3：开通 Agent Sandbox 并安装组件

这是一次性服务开通、RAM 授权和动态组件配置阶段。组件版本、配置 Schema 和服务协议可能变化，因此不在脚本中硬编码。

给 Codex 的请求：

> 使用 `$agent-browser` 打开杭州 ACS 集群的组件管理页，只操作目标集群。先完成 Agent Sandbox 商品/公测服务开通，再安装组件；在涉及服务协议、RAM 角色、计费 ALB 或公网入口时暂停让我确认。安装或升级官方当前支持的 CoreDNS、ALB Ingress Controller、`ack-agent-identity`、`ack-agent-sandbox-controller` 和 `ack-sandbox-manager`，不要在输出中显示 Admin API Key。

执行要求：

1. 用户在自己的浏览器登录阿里云，Codex 复用已认证会话；不得读取或输出 Cookie。
2. 开通 Agent Sandbox 服务商品。组件安装成功不等于商品已开通；若 Sandbox Pod 返回 commodity/service not activated 的 403，停止创建重试，回到官方开通页完成服务激活。
   商品/协议开通完成后，组件安装、状态查询、修改和卸载优先使用 `$alicloud-acs-cluster` 的 `install-addon`、`addon-status`、`modify-addon`、`uninstall-addon`；包含 Admin API Key 的配置只能通过权限 `0600` 的 `--config-file` 传入，禁止使用会回显全部 addon config 的查询结果。
3. 确认 `acs-virtual-node >= v2.17.0`；Kube Scheduler 版本满足当前 Kubernetes 版本要求。
4. 安装或升级：
   - `managed-coredns`，等待 addon `active`；若后补安装，重建已有 Manager、Gateway 和 Sandbox Pod，使 `/etc/resolv.conf` 使用集群 DNS
   - `ack-agent-sandbox-controller >= v0.5.14-release.1`
   - `ack-sandbox-manager >= v0.6.0`
   - ACS 支持的 ALB Ingress Controller
   - 需要 NAS 时确认已安装 `csi-provisioner`
   - 需要 OSS Agent Identity 时，先开启 RRSA OIDC，再使用更高的存储功能基线：`ack-agent-identity >= v0.4.0`、`ack-agent-sandbox-controller >= v0.5.22-release.1`、`ack-sandbox-manager >= v0.6.8`，并启用 `agentTokenDelegation` 和两个组件的 `identityProvider`
5. 首次安装 controller 时，由用户确认授权 `AliyunCSManagedAgentSandboxRole`。
6. 公网路径只有在权威 NS、ICP 备案和证书方案三项预检都通过后才创建 ALB；否则跳过 ALB，采用第 9 节私有协议验收。
7. manager 配置：
   - `className=alb`
   - `domain=<SANDBOX_DOMAIN>`，不带 `*.`
   - `adminApiKey` 由用户直接从密码管理器填入，Codex 不读取
   - 禁止对 Manager Pod 执行 `kubectl describe pod` 或导出完整容器参数；部分组件版本会把 Admin API Key 放在启动参数中。使用脱敏巡检脚本和限定 JSONPath；一旦误暴露立即轮换组件配置中的 Key
8. 为 ALB 和 `sandbox-system/sandbox-manager` Ingress 配置 HTTPS 443。
9. 将根域名、`api.${SANDBOX_DOMAIN}` 和 `*.${SANDBOX_DOMAIN}` 解析至 Ingress 返回的 ALB 域名，并验证权威解析、证书链和 ICP 放行。新集群未必自动创建 `AlbConfig`/`IngressClass`；先显式创建两者，再安装依赖 `className=alb` 的 manager。

检查命令：

```bash
kubectl get pods,svc,ingress -n sandbox-system -o wide
kubectl get ingress sandbox-manager -n sandbox-system \
  -o jsonpath='{range .status.loadBalancer.ingress[*]}{.hostname}{.ip}{"\n"}{end}'
kubectl get crd | rg 'agents.kruise.io|network.alibabacloud.com'
```

阶段验收：

- controller 和 manager Pod 全部 Ready，无持续重启。
- `sandbox-manager` Ingress 有可达地址，HTTPS 证书与域名匹配。
- CRD 已安装；manager 日志没有持续鉴权、路由或 Redis 限流异常。
- Admin API Key 未出现在命令历史、截图和证据中。

若 RRSA 是在 `ack-agent-identity` 安装后才开启，检查其 validating webhook 的 `caBundle` 非空。出现 `x509: certificate signed by unknown authority` 且 `caBundle` 为空时，先缩容 SandboxSet，再按 Manager → Controller → Identity 卸载，随后在 RRSA 已开启的前提下按 Identity → Controller → Manager 重装；不要通过关闭 TLS 校验绕过。

## 8. 阶段 4：发布 SandboxSet 和一个 Sandbox

本次只启用 `agent-runtime`，满足 E2B 的代码、文件和命令接口；不测试 OSS 时不注入高权限 CSI sidecar。

```bash
kubectl apply -f - <<'YAML'
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxSet
metadata:
  name: code-interpreter
  namespace: default
  labels:
    app.kubernetes.io/managed-by: codex
    app.kubernetes.io/part-of: acs-agent-sandbox-acceptance
spec:
  replicas: 1
  runtimes:
    - name: agent-runtime
  template:
    metadata:
      labels:
        alibabacloud.com/acs: "true"
        alibabacloud.com/compute-class: agent-sandbox
        alibabacloud.com/compute-qos: default
        app.kubernetes.io/managed-by: codex
        app.kubernetes.io/part-of: acs-agent-sandbox-acceptance
    spec:
      automountServiceAccountToken: false
      containers:
        - name: sandbox
          image: registry-cn-hangzhou-vpc.ack.aliyuncs.com/acs/code-interpreter:v1.6
          imagePullPolicy: IfNotPresent
          resources:
            requests:
              cpu: "1"
              memory: 1Gi
              ephemeral-storage: 30Gi
            limits:
              cpu: "1"
              memory: 1Gi
      terminationGracePeriodSeconds: 30
YAML

kubectl wait --for=jsonpath='{.status.availableReplicas}'=1 \
  sandboxset/code-interpreter --timeout=10m
kubectl get sandboxset code-interpreter -o yaml
kubectl get sandbox -l agents.kruise.io/sandbox-pool=code-interpreter -o wide
```

阶段验收：

- `SandboxSet.spec.replicas=1` 且 `status.availableReplicas=1`。
- 预热 Sandbox 为 `Running`、`Ready=True`、未领取状态。
- Pod 使用杭州 VPC 镜像地址、ACS `agent-sandbox` 计算类型。
- ServiceAccount Token 未挂载。

### 8.1 可选：准备 OSS 或 NAS 存储池

基础池 `code-interpreter` 保持无 CSI。需要挂载时，另建 `code-interpreter-storage`，避免扩大所有 Sandbox 的特权边界。`csi` runtime 会注入特权容器并挂载宿主机 `/var/run/csi`；用户必须接受该隔离变化。runtime 配置只作用于新建 Sandbox。

```bash
kubectl apply -f - <<'YAML'
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxSet
metadata:
  name: code-interpreter-storage
  namespace: default
  labels:
    app.kubernetes.io/managed-by: codex
    app.kubernetes.io/part-of: acs-agent-sandbox-acceptance
spec:
  replicas: 1
  runtimes:
    - name: csi
    - name: agent-runtime
  template:
    metadata:
      annotations:
        network.alibabacloud.com/wait-clusterip-ready: "*"
      labels:
        alibabacloud.com/acs: "true"
        alibabacloud.com/compute-class: agent-sandbox
        alibabacloud.com/compute-qos: default
        app.kubernetes.io/managed-by: codex
        app.kubernetes.io/part-of: acs-agent-sandbox-acceptance
    spec:
      automountServiceAccountToken: false
      dnsPolicy: ClusterFirst
      containers:
        - name: sandbox
          image: registry-cn-hangzhou-vpc.ack.aliyuncs.com/acs/code-interpreter:v1.6
          imagePullPolicy: IfNotPresent
          resources:
            requests: {cpu: "1", memory: 1Gi, ephemeral-storage: 30Gi}
            limits: {cpu: "1", memory: 1Gi}
YAML
kubectl wait --for=jsonpath='{.status.availableReplicas}'=1 \
  sandboxset/code-interpreter-storage --timeout=10m
```

以下二选一；如需声明 OSS、NAS 均已验证，则两条都执行。

#### 路径 A：OSS + Agent Identity

1. 确认 `managed-coredns=active`，并从一个新建 Sandbox 验证 `/etc/resolv.conf` 指向 Service CIDR 内的 DNS，且能解析 `id-provider.ack-agent-identity.svc` 与 `credential-provider.ack-agent-identity.svc`。模板必须同时具有 `dnsPolicy: ClusterFirst` 和 `network.alibabacloud.com/wait-clusterip-ready: "*"`。
2. 用户确认后，Codex 使用 `$aliyun-oss-ossutil` 在 `cn-hangzhou` 创建或检查专用 Bucket 和 `sandbox-acceptance/` 前缀，记录名称、Region、保留/删除策略，不在 Sandbox 中配置 AK。
3. 在安装 Agent Identity 前启用 RRSA OIDC；按官网创建 `AgentIdentity`、`CredentialProvider`、`AgentRole`、`AgentRoleBinding`。RAM 角色是权限上限，CredentialProvider 再收窄到指定 Bucket 前缀。固定信任主体为 `system:serviceaccount:ack-agent-identity:credential-provider`。
4. 创建 `pv-oss-sandbox`：CSI driver 为 `ossplugin.csi.alibabacloud.com`，`volumeHandle` 等于 PV 名，`authType=agent-identity`，`volumeAttributes.url` 为 `https://oss-cn-hangzhou-internal.aliyuncs.com`，回收策略为 `Retain`，禁止 `nodePublishSecretRef`。非 root 验收镜像需要经过审查的写权限；专用验收 Bucket 可用 `otherOpts="-o sigv4 -o region=cn-hangzhou -o umask=000 -o allow_other"`。`umask=022` 对 root 所有的挂载点通常只能读，`ReadWriteMany` 本身不保证进程可写。
5. TrafficPolicy/安全组仅放通 CoreDNS、`credential-provider.ack-agent-identity.svc:8443` 和杭州 OSS 内网 endpoint。

完整 PV 和 E2B metadata 示例见 `skills/compute/acs/alicloud-acs-agent-sandbox/references/storage-mounts.md`。

#### 路径 B：NAS

1. 用户确认计费后，Codex 使用 `$agent-browser` 创建杭州通用型 NAS（NFS）及可用挂载点；挂载点必须属于 `ACS_DEMO_VPC_ID`，权限组仅允许 Sandbox 网段。ACS 仅支持 NFSv3，不支持 SMB 或跨 VPC 挂载。
2. 创建 `pv-nas-sandbox`：driver 为 `nasplugin.csi.alibabacloud.com`，`volumeHandle` 等于 PV 名，`server` 为杭州 NAS 挂载点，`path=/agent-sandbox`，mount options 为 `nolock,tcp,noresvport` 和 `vers=3`，回收策略为 `Retain`。
3. 不设置 `securityContext.fsGroup`，也不在挂载期间删除 NAS 挂载点。通用型 NAS 新建子目录通常为 root 所有；使用一次性、最小权限的初始化 Pod 创建 `/agent-sandbox` 并设置预期 owner/mode，完成后立即删除该 Pod，禁止把 NAS 根目录整体放宽。

完整静态 PV 示例见 `skills/compute/acs/alicloud-acs-agent-sandbox/references/storage-mounts.md`。

## 9. 阶段 5：E2B 整体功能验收与巡检

用户在受保护终端设置以下变量，Codex 只检查“是否存在”，不读取值：

```bash
export E2B_DOMAIN="<SANDBOX_DOMAIN>"
export E2B_API_KEY="<PROTECTED_ADMIN_OR_TENANT_KEY>"
python3 -m pip install "e2b-code-interpreter==2.7.0" "e2b==2.24.0"
```

公网 HTTPS 未满足 ICP 门槛时使用私有协议：

```bash
python3 -m pip install \
  'git+https://github.com/openkruise/agents.git#subdirectory=sdk/customized_e2b'
kubectl port-forward -n sandbox-system service/sandbox-manager 7788:7788
export E2B_DOMAIN="localhost:7788"
# 下列所有 smoke test 增加 --private-protocol
```

私有协议通过本地 port-forward 使用 HTTP，只允许验收使用。Manager/Gateway 重建后旧 port-forward 会断开，必须重新建立。
下面命令按本次私有协议验收书写；执行公网 HTTPS 验收时移除 `--private-protocol` 并把 `E2B_DOMAIN` 改为已备案的正式域名。

执行 E2B smoke test：

```bash
python3 skills/compute/acs/alicloud-acs-agent-sandbox/scripts/e2b_smoke_test.py \
  --private-protocol \
  --template code-interpreter --timeout 300 \
  --output output/acs-agent-sandbox-cn-hangzhou/40-acceptance/e2b-smoke.json
```

若选择 OSS，执行挂载验收：

```bash
python3 skills/compute/acs/alicloud-acs-agent-sandbox/scripts/e2b_smoke_test.py \
  --private-protocol \
  --template code-interpreter-storage --timeout 300 \
  --storage-type oss --storage-pv pv-oss-sandbox \
  --storage-mount-path /mnt/oss --storage-sub-path sandbox-acceptance \
  --credential-provider "<CREDENTIAL_PROVIDER_NAME>" \
  --agent-name "<AGENT_IDENTITY_NAME>" \
  --output output/acs-agent-sandbox-cn-hangzhou/50-storage/oss-smoke.json
```

若选择 NAS，执行挂载验收：

```bash
python3 skills/compute/acs/alicloud-acs-agent-sandbox/scripts/e2b_smoke_test.py \
  --private-protocol \
  --template code-interpreter-storage --timeout 300 \
  --storage-type nas --storage-pv pv-nas-sandbox \
  --storage-mount-path /mnt/shared \
  --output output/acs-agent-sandbox-cn-hangzhou/50-storage/nas-smoke.json
```

存储脚本通过 E2B metadata 动态挂载指定 PV，检查目录可读；读写模式创建、读取并删除唯一标记，最后无论成功与否都尝试 `kill()`。只读验收加 `--storage-read-only`，脚本不会尝试写入。OSS 路径还需检查 Pod 的 `security.agents.kruise.io/token-status`，但禁止把 token 或凭证响应写入证据。

该脚本按顺序：

1. 从 `code-interpreter` 预热池领取一个 Sandbox。
2. 调用 `run_code` 并检查标准输出。
3. 调用 `files.write` 和 `files.read`。
4. 调用 `commands.run` 读取同一个文件。
5. 在 `finally` 中调用 `kill()`，无论验收成功与否都尝试释放已领取 Sandbox。

执行只读巡检：

```bash
python3 skills/compute/acs/alicloud-acs-agent-sandbox/scripts/inspect_agent_sandbox.py \
  --output output/acs-agent-sandbox-cn-hangzhou/40-acceptance/inspection.json

kubectl get sandbox,sandboxset,sandboxclaim,checkpoint,sandboxupdateops -A
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp
kubectl get pods -n sandbox-system -o wide
```

### 9.1 总体验收矩阵

| 编号 | 验收项 | 通过标准 | 证据 |
|---|---|---|---|
| A01 | Region | 集群为 `cn-hangzhou` | `20-cluster/create-result.json` |
| A02 | 网络 | VPC、双可用区 VSwitch、Service CIDR 与规划一致且不重叠 | `10-network/*.json` |
| A03 | 集群 | `state=running`、虚拟节点 Ready、系统 Pod 正常 | kubectl 脱敏输出 |
| A04 | 删除保护 | 集群构建和验收期间为开启状态 | cluster describe 输出 |
| A05 | Sandbox 组件 | controller/manager/Ingress Ready | `kubectl get` 输出 |
| A06 | HTTPS/DNS | E2B 域名解析正确、证书匹配、无明文 HTTP | TLS 检查摘要 |
| A07 | 预热池 | 期望副本 1、可用副本 1 | SandboxSet 状态 |
| A08 | Sandbox 就绪 | `Running` 且 `Ready=True` | inspection JSON |
| A09 | 代码执行 | `runCode=true` | `e2b-smoke.json` |
| A10 | 文件接口 | `fileWriteRead=true` | `e2b-smoke.json` |
| A11 | 命令接口 | `commandRun=true` | `e2b-smoke.json` |
| A12 | 自动清理 | `cleanup.attempted=true` 且 `cleanup.succeeded=true` | `e2b-smoke.json` |
| A13 | 安全 | 未挂载 SA Token；证据无 API Key/KubeConfig | YAML 和证据复核 |
| A14 | 巡检 | 无 Critical/High；Medium 有明确接受或整改结论 | `inspection.json` |
| A15 | 存储池（选择存储时） | `csi` 与 `agent-runtime` 已注入，新 Sandbox Ready | SandboxSet/Pod 脱敏状态 |
| A16 | OSS（选择 OSS 时） | Agent Identity 发放成功、挂载可读、读写清理通过 | `50-storage/oss-smoke.json` |
| A17 | NAS（选择 NAS 时） | 同 VPC NFSv3 挂载可读、读写清理通过 | `50-storage/nas-smoke.json` |
| A18 | 存储安全 | 无长期 AK、Secret、token 响应进入 Sandbox 或证据 | 证据扫描与 PV 脱敏 YAML |

无存储范围时 A01–A14 全部通过；选择存储时还必须通过 A15、A18 以及对应的 A16 或 A17，才能签署“杭州 ACS Agent Sandbox 整体功能验收通过”。若声明两种后端均支持，则 A16、A17 都必须通过。

## 10. 阶段 6：逐步完整释放

### 10.1 释放前确认

Codex 先输出待删除资源清单，用户再次确认。确认内容至少包括：Sandbox ID、SandboxSet、PV、OSS Bucket/Agent Identity 对象或 NAS 文件系统/挂载点、Ingress/ALB、集群 ID、VSwitch ID、VPC ID，以及是否删除 SLS/PrivateZone 等关联资源。

```bash
kubectl get sandbox,sandboxset,sandboxclaim,checkpoint,sandboxupdateops -A
kubectl get ingress,service -A
kubectl get pv
python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py resources \
  --region "$ACS_DEMO_REGION" --cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --with-addon-resources \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/resources-before.json
```

### 10.2 删除 Sandbox 层

smoke test 正常结束时已 kill 已领取 Sandbox。仍需确认并清理残留：

```bash
kubectl delete sandboxclaim --all -n default --wait=true
kubectl delete checkpoint,sandboxupdateops --all -n default --wait=true
kubectl delete sandboxset code-interpreter-storage -n default --ignore-not-found --wait=true
kubectl delete sandboxset code-interpreter -n default --wait=true
kubectl get sandbox -n default
```

如存在不属于本次验收的对象，停止使用 `--all`，改为逐个按名称删除。

### 10.3 释放存储

1. 确认存储 SandboxSet 已缩容/删除，且无 Sandbox 或 CSI sidecar 引用 PV。
2. 删除本次创建的 `pv-oss-sandbox` 或 `pv-nas-sandbox`。`Retain` 不会删除外部数据服务。
3. OSS：先删除不再使用的 `AgentRoleBinding`、`AgentRole`、`CredentialProvider`、`AgentIdentity`，RAM 角色最后删除；用 `$aliyun-oss-ossutil` 盘点精确 Bucket/前缀，经用户确认后才删除测试对象或专用 Bucket。
4. NAS：确认无其他客户端后，经用户确认再由 `$agent-browser` 删除挂载点和 NAS 文件系统。删除 PV 不会停止 NAS 计费。
5. 重新查询 PV、OSS/NAS 和 RAM 对象，保存脱敏的释放证据。

### 10.4 删除入口和 Agent Sandbox 组件

1. 停止本地 port-forward。删除 `sandbox-manager` Ingress 并等待 finalizer 完成；在 ALB Controller 仍安装时删除专用 `AlbConfig`，等待 ALB ID 查询为空，再删除 `IngressClass`。
2. 通过组件管理依次卸载 `ack-sandbox-manager`、`ack-agent-sandbox-controller`、`ack-agent-identity`。
3. 若 ALB Ingress Controller 和 `managed-coredns` 仅供本次验收使用，可交由集群关联资源删除或在所有依赖消失后卸载。
4. 删除本次创建的 DNS 记录和证书绑定；证书本体是否删除取决于是否被其他系统复用。
5. 再次执行 `resources --with-addon-resources`，确认 ALB 等组件资源的删除行为。

### 10.5 删除 ACS 集群

先预览关闭保护和删除请求：

```bash
python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py disable-deletion-protection \
  --region "$ACS_DEMO_REGION" --cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --confirm-cluster-id "$ACS_DEMO_CLUSTER_ID" --dry-run

python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py delete \
  --region "$ACS_DEMO_REGION" --cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --confirm-cluster-id "$ACS_DEMO_CLUSTER_ID" --delete-associated --dry-run \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/delete-preview.json
```

用户确认后执行真实删除：

```bash
python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py disable-deletion-protection \
  --region "$ACS_DEMO_REGION" --cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --confirm-cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/protection-disabled.json

python3 skills/compute/acs/alicloud-acs-cluster/scripts/acs_cluster.py delete \
  --region "$ACS_DEMO_REGION" --cluster-id "$ACS_DEMO_CLUSTER_ID" \
  --confirm-cluster-id "$ACS_DEMO_CLUSTER_ID" --delete-associated \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/cluster-delete.json
```

等待集群查询返回不存在，并在控制台/OpenAPI 复核关联的 CLB、EIP、NAT/SNAT、安全组、ALB、SLS、PrivateZone 和 RRSA OIDC provider。集群对象消失不代表 ACS Pod ENI 已完成异步回收；继续查询目标 VPC 的 ENI，直到为零。任何保留资源必须记录 ID、费用和责任人。

### 10.6 删除 VSwitch 和 VPC

只有集群与全部 ENI/负载均衡/NAT 依赖消失后才执行：

```bash
python3 skills/network/vpc/aliyun-vpc-manage/scripts/delete_vswitch.py \
  --region "$ACS_DEMO_REGION" --vswitch-id "$ACS_DEMO_VSW_A" \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/vswitch-a-delete.json

python3 skills/network/vpc/aliyun-vpc-manage/scripts/delete_vswitch.py \
  --region "$ACS_DEMO_REGION" --vswitch-id "$ACS_DEMO_VSW_B" \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/vswitch-b-delete.json

python3 skills/network/vpc/aliyun-vpc-manage/scripts/delete_vpc.py \
  --region "$ACS_DEMO_REGION" --vpc-id "$ACS_DEMO_VPC_ID" \
  --output output/acs-agent-sandbox-cn-hangzhou/90-teardown/vpc-delete.json
```

若 VSwitch/VPC 返回 `DependencyViolation.NetworkInterface`，禁止反复盲删或强删主网卡。先按目标 VPC 查询 ENI 及关联 `acs-*` 实例，等待 ACS 异步垃圾回收；同时查询 NAT/EIP、ALB/CLB、安全组、路由表和 PrivateZone，按依赖顺序清理后再重试。

### 10.7 本地和凭证清理

- 验证 `ACS_DEMO_KUBECONFIG` 指向本次生成的临时文件后，使用 `unlink "$ACS_DEMO_KUBECONFIG"` 删除；不要把该路径放入证据目录。
- 清除当前终端中的 `E2B_API_KEY`、临时 STS 变量和资源 ID 变量。
- 不删除仍被其他项目使用的域名、证书或共享凭证。
- 保留的验收证据必须再次扫描，确保没有 AK、API Key、JWT、Cookie、KubeConfig 或私钥。

### 10.8 完整释放验收

| 编号 | 项目 | 通过标准 |
|---|---|---|
| D01 | Sandbox | 无 Claim、Checkpoint、SandboxSet、Sandbox 残留 |
| D02 | 入口 | 测试 DNS 记录和 ALB/Ingress 已删除或明确复用 |
| D03 | 集群 | Cluster ID 查询不存在 |
| D04 | 集群关联资源 | CLB/EIP/NAT/SNAT/安全组/ALB/SLS/PrivateZone 均已删除或明确保留 |
| D05 | 网络 | 两个 VSwitch 和 VPC 查询不存在 |
| D06 | 本地敏感文件 | 临时 KubeConfig 与临时密钥文件已清除 |
| D07 | 计费 | 资源账单/控制台无本次实施产生的持续计费资源 |
| D08 | 存储（选择存储时） | PV、测试对象/Bucket 或 NAS/挂载点、Agent Identity/RAM 对象均已删除或明确保留，保留项有费用和责任人 |

只有 D01–D07 以及选择存储时的 D08 全部通过，才能签署“资源完整释放完成”。

## 11. 推荐的 Codex 总控请求

实际执行时可直接向 Codex 提交：

> 严格按照 `.docs/acs-agent-sandbox-cn-hangzhou-implementation-and-acceptance.md` 执行。使用 `$aliyun-vpc-manage`、`$alicloud-acs-cluster`、`$alicloud-acs-agent-sandbox`，必要时使用 `$agent-browser` 完成一次性控制台开通。先只做预检并给出成本、权限、CIDR 和待创建资源摘要；每个计费、公网暴露、授权或删除步骤都等待我明确确认。所有证据写入 `output/acs-agent-sandbox-cn-hangzhou/`，不得读取或输出任何密钥、Cookie 或 KubeConfig 内容。每个阶段只有验收通过后才能进入下一阶段，释放时严格逆序并最终证明无持续计费资源。

## 12. 2026-08-11 杭州实测记录

本手册已在一个一次性 `cn-hangzhou` 环境完成全链路验证。实测范围包括双可用区 VPC/VSwitch、ACS 集群、Agent Sandbox 组件、E2B 基础能力、NAS 读写、OSS Agent Identity 免密读写、巡检和逆序释放。证据使用脱敏 JSON 保存，未保留 KubeConfig、API Key、AccessKey、Cookie 或私钥。

实测结论：

- E2B `run_code`、文件读写、命令执行和 Sandbox 回收均通过；公网 HTTPS 在域名满足中国内地备案要求时可用，未备案域名应使用本地 port-forward 私有协议完成平台验收，不能把备案拦截误判为 Sandbox 故障。
- RRSA 必须在安装 Agent Identity 前启用。若顺序相反，Webhook `caBundle` 可能为空并出现 TLS 信任错误；修复方式是启用 RRSA 后重装相关组件并复核 Webhook。
- OSS CSI 依赖集群 DNS。仅添加 DNS 注解不足以替代 `managed-coredns`；补装 CoreDNS 后还需重建或滚动 Manager、Gateway 和 Sandbox 工作负载。非 root Sandbox 的 OSS 写入验收使用 `umask=000`。
- NAS 使用专用子目录，并由一次性 root 初始化 Pod 创建目录及设置权限；随后 Agent Sandbox 的读、写、读回和测试文件清理均通过。
- 最终巡检达到 `no_immediate_findings`。释放阶段确认 Sandbox/PV/身份对象、Agent Sandbox 组件、ALB 与 DNS、OSS、NAS、ACS 集群及其 CLB/EIP/NAT/安全组、VSwitch 和 VPC 均不存在。
- ACS 集群对象删除后，Pod ENI 仍可能延迟回收。实测必须等待目标 VPC 的 ENI 数量降为零，之后才能删除残留安全组、VSwitch 和 VPC；禁止强删仍在使用的主网卡。

这次实测验证的是手册所述流程和验收条件，不代表任何长期环境的成本、配额、备案或复用策略。生产实施仍需执行第 2 节预检，并保留每次运行自己的证据和审批记录。

## 13. 官方依据

- [ACS 开服地域](https://help.aliyun.com/zh/cs/product-overview/open-service-area)
- [创建 ACS 集群](https://help.aliyun.com/zh/cs/user-guide/create-an-acs-cluster)
- [ACS 集群网络规划](https://help.aliyun.com/zh/cs/user-guide/acs-cluster-network-planning)
- [删除 ACS 集群](https://help.aliyun.com/zh/cs/user-guide/deleting-a-cluster)
- [Agent Sandbox 概述与计费](https://help.aliyun.com/zh/cs/user-guide/agent-sandbox/)
- [创建 Agent Sandbox](https://help.aliyun.com/zh/cs/user-guide/create-an-agent-sandbox)
- [Agent Sandbox 自动注入 CSI sidecar](https://help.aliyun.com/zh/cs/user-guide/configure-automatic-sidecar-injection-for-agent-sandbox)
- [Agent Sandbox 挂载 OSS](https://help.aliyun.com/zh/cs/mount-oss-storage-for-an-agent-sandbox)
- [ACS 使用 NAS 存储卷](https://help.aliyun.com/zh/cs/user-guide/use-nas-storage-volumes)
- [ACS 使用 NAS 静态存储卷](https://help.aliyun.com/zh/cs/user-guide/mount-statically-provisioned-nas-volumes)
- [CreateCluster OpenAPI](https://api.aliyun.com/meta/v1/products/CS/versions/2015-12-15/apis/CreateCluster/api.json)
- [DescribeClusterResources OpenAPI](https://api.aliyun.com/meta/v1/products/CS/versions/2015-12-15/apis/DescribeClusterResources/api.json)
- [DeleteCluster OpenAPI](https://api.aliyun.com/meta/v1/products/CS/versions/2015-12-15/apis/DeleteCluster/api.json)
