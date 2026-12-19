## `azul-zulu:25-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:6e526fa1d2ab75cc3c59f7f4775f3947513187df2783c45a03b7199183e63553
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:25-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:115b81fd0bf4bb2adc3160c87feb33179ee75564a8baef68de245569276ab38c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.5 MB (118464122 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5237146752e92b951f64f5c8f657733c609b6b5196f3846c9e65d64bb912eda1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:49 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:39:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:39:49 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:39:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24d79eb00a5a7f94a7b3750a30d30afb42ceed3bbda2d97fd2ad83b40f3ffd2`  
		Last Modified: Sat, 19 Dec 2026 02:40:02 GMT  
		Size: 88.5 MB (88534307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:b444d7a9f418c3a34ac994c008ba96a153ef815fab64a0403605579334520293
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb669be9b0197c5f3fd7f3210109f1207807ffcc98ff83491718f84cdf6d6fd4`

```dockerfile
```

-	Layers:
	-	`sha256:ed0f3102872a3957c544a10303bb9cbe38cdf61d9c9611b118f9265ca16ad907`  
		Last Modified: Sat, 19 Dec 2026 02:40:00 GMT  
		Size: 9.3 KB (9306 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:25-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:f19b0ce3bff44ec5830e2965979cd390041025055d3ba3b5ad33ffe8a31a837f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.4 MB (118407939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38447def78e7a467932d895da855fb0041d848cb7a176189180d9be4c43353bf`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:07 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:07 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:07 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecc49604c2ae4ee5c3b8d0d1f118a36c72647a22c440f005491b904b1d8cc61d`  
		Last Modified: Sat, 19 Dec 2026 02:44:21 GMT  
		Size: 88.1 MB (88123648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:5ea5508824ba1343626faff1f1f258fc0fd2e18789a8e399e52ed7f6863e0a5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01b26cff4a7fcbc81bb5a816ab43bbb4e08a80a2884292df04ccf9fe2703b8f0`

```dockerfile
```

-	Layers:
	-	`sha256:cd84207262d21cb76bbe52ed191d87ae6c214056672a7ce166725dfce3a57430`  
		Last Modified: Sat, 19 Dec 2026 02:44:19 GMT  
		Size: 9.4 KB (9412 bytes)  
		MIME: application/vnd.in-toto+json
