## `azul-zulu:21-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:de66a4067959c17c7de50673fc9dbd694dbaa23043b49ddee1a7194bd322a249
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:21-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:764045aaa1556a3f730bf244d6f7956686fa04c6b4c65e5d870a985ee87be59f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.3 MB (195293494 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4092f5e2ae384d1d6c29835cbf9caa9ef1cc80f51d477aaa0bacdf4bbdda9ee8`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:48 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:48 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
# Sat, 19 Dec 2026 02:38:48 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2c29472f0a5da2681f660ff77a4efac19af32a4269f182f92d92be114e1c4f6`  
		Last Modified: Sat, 19 Dec 2026 02:39:03 GMT  
		Size: 165.4 MB (165363679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:baf3cb49f8dd1565688f7e4af8480888ad4aba1ac8100dcdde576e858c6e231e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc82f6f32877a438fe0c9beef147c13b55ff16fa140491716953151e3a12da1f`

```dockerfile
```

-	Layers:
	-	`sha256:0d075d22710c49bea71a45727b2a4fbb94b31c6e5b04b15cc51991a08ba1aad6`  
		Last Modified: Sat, 19 Dec 2026 02:38:59 GMT  
		Size: 9.5 KB (9517 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:21-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:81b700dbd83adc22201a25608a89de1f868abc80d8ac0808c7f8d25a4297415d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.0 MB (194953073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c52646a3e872293ccfffcda4544f597ce1e745eb51e6c27606a0fe70336ec087`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:25 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:43:25 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:43:25 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
# Sat, 19 Dec 2026 02:43:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b81344e9bc18e06b82de665c1782f41e8f71ad3d5ce4751044cc2adfb1931f4d`  
		Last Modified: Sat, 19 Dec 2026 02:43:42 GMT  
		Size: 164.7 MB (164668782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:cf07d9b710410ad166ff53104c53e00b585f32a36a1db18ba8079e8d8dcd4c12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63c8183b39653849c340edcaca4376536a6cbd09cb4664565561f62d342e71fa`

```dockerfile
```

-	Layers:
	-	`sha256:044706388ed8c6e3f0bc5e325b3aa398ae45aad0bb0bc39f860b7e337b7ca6a0`  
		Last Modified: Sat, 19 Dec 2026 02:43:38 GMT  
		Size: 9.6 KB (9633 bytes)  
		MIME: application/vnd.in-toto+json
