<html>
<body>
<!--StartFragment--><html><head></head><body><p>다음은 제공된 <code>lpromotion-gemmap-backend</code> 소스코드의 <code>k8s</code> 폴더 구조와 Kubernetes 배포 설정에 대한 상세 기술 문서입니다.</p>
<hr>
<h1>Kubernetes 배포 설정 상세 분석</h1>
<p>본 문서는 <code>gemmap-backend</code> 프로젝트의 Kubernetes 배포 설정을 분석하며, 환경별 구성을 위해 <strong>Kustomize</strong>를 활용한 구조를 상세히 기술합니다.</p>
<h2>1. 배포 구조 개요 (Kustomize Structure)</h2>
<p>이 프로젝트는 Kustomize를 사용하여 기본적인 리소스 정의와 환경별 설정을 분리하고 있습니다.</p>
<h3>Base (기반 설정: <code>k8s/base</code>)</h3>
<p><code>base</code> 디렉토리는 환경에 독립적인 최소한의 Kubernetes 리소스 정의를 포함합니다.</p>
<ul>
<li><strong>구성 요소:</strong> <code>deployment.yaml</code>, <code>service.yaml</code>, <code>ingress.yaml</code>.</li>
<li><strong>역할:</strong> 애플리케이션의 이름, 레이블, 기본 리소스 요청 및 제한, 서비스 포트, 기본 Ingress 설정을 정의합니다.</li>
<li><strong>kustomization.yaml:</strong> 세 가지 핵심 리소스(<code>deployment.yaml</code>, <code>service.yaml</code>, <code>ingress.yaml</code>)를 모으는 역할을 합니다.</li>
</ul>
<h3>Overlays (환경 설정: <code>k8s/overlays/dev</code>)</h3>
<p><code>dev</code> 오버레이는 <code>base</code> 구성을 가져와 개발 환경에 맞게 특정 필드를 수정(Patch)하거나 추가 리소스를 정의합니다.</p>
<ul>
<li><strong>Namespace 설정:</strong> 모든 리소스는 <code>dev</code> 네임스페이스에 배포되도록 명시되어 있습니다.</li>
<li><strong>포함 리소스:</strong> <code>../../base</code> 디렉토리의 모든 리소스와 <code>configmap.yaml</code> 파일을 포함합니다.</li>
<li><strong>패치 적용:</strong> 총 5개의 패치 파일을 <code>kustomization.yaml</code> 내 <code>patches</code> 섹션을 통해 <code>Deployment</code>, <code>Service</code>, <code>Ingress</code> 리소스에 적용합니다.</li>
</ul>
<h2>2. 환경별 (dev) 패치 전략 분석</h2>
<p><code>k8s/overlays/dev</code> 디렉토리의 패치 파일들은 <code>base</code>에 정의된 리소스의 특정 필드만 수정하는 전략을 사용합니다.</p>

패치 파일 | 대상 리소스 | 적용 내용 | 상세 분석
-- | -- | -- | --
deployment-replicas-patch.yaml | Deployment (gemmap-api) | 레플리카 수 수정 | replicas를 1로 명시적으로 설정합니다.
deployment-imagepullsecret-patch.yaml | Deployment (gemmap-api) | 이미지 풀 시크릿/정책 추가 | spec.template.spec.imagePullSecrets에 regcred를 추가하고, imagePullPolicy: Always를 설정합니다.
deployment-secret-patch.yaml | Deployment (gemmap-api) | Secret 환경 변수 주입 | envFrom을 사용하여 gemmap-db-secret에 정의된 모든 키-값을 환경 변수로 주입합니다.
ingress-patch.yaml | Ingress (gemmap-api) | 호스트, TLS, Nginx 설정 수정 | 라우팅 호스트를 api-dev.gemmap.site로 변경하고, Nginx 프록시 타임아웃 및 본문 크기를 설정합니다.
service-selector-patch.yaml | Service (gemmap-service) | Selector 교체 | $patch: replace 지시어를 사용하여 기본 selector를 frontedBy: gemmap-service로 완전히 대체합니다.


<hr>
<blockquote>
<p><strong>비유적 설명:</strong> 이 Kustomize 구조는 맞춤 정장을 제작하는 과정과 유사합니다.</p>
<ul>
<li><strong>Base:</strong> 정장의 기본 패턴 (Deployment, Service, Ingress의 형태와 기능 정의)입니다.</li>
<li><strong>Overlays/dev:</strong> 개발 환경에 맞춘 커스터마이징 주문서입니다. (예: <code>replicas</code>를 1개로, 원단(이미지)은 특정 창고(Secret)에서 가져오고, 겉단 레이블(Selector)을 트래픽 관리자가 인식하는 특수 태그로 변경하는 것)입니다. 이로써 기본 패턴을 건드리지 않고 환경별 배포를 일관성 있게 관리할 수 있습니다.</li>
</ul>
</blockquote></body></html><!--EndFragment-->
</body>
</html>