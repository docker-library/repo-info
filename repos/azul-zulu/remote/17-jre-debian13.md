## `azul-zulu:17-jre-debian13`

```console
$ docker pull azul-zulu@sha256:32a9339fa91796fcebcd46842552d0b5c2dec46aa12c238cfe2d408301e8cb20
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:17-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:58d3ac5286edfd177eda96595456fe29a024a100d230cf713a847aaea654545f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.2 MB (101197148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10b5cff61631e02d210ade00f1da8aa0911668339dd10cf453800b16e8871a1c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:14 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:14 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:14 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f251608578111c595ca2c4f8442a33e5a379d3219054a2deeb172f29b48b18d`  
		Last Modified: Sat, 19 Dec 2026 02:38:25 GMT  
		Size: 71.3 MB (71267333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:cbc722c20524647875ca406005e07371d7ce2c15e5f2bb611554f0d52716b987
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9199 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea941bda90687cf3faca8012249cd37e4ec091b23d7751c1a32834a43dae6204`

```dockerfile
```

-	Layers:
	-	`sha256:4147c74ef09da37cbf19b85ddfa4aab72bdf0392404c5963a21c8181c9ac9584`  
		Last Modified: Sat, 19 Dec 2026 02:38:23 GMT  
		Size: 9.2 KB (9199 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:17-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:36cf84ad4aac0e18111f2f53188b255b128f97e624f267111333debed8cd78ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.6 MB (101610132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d630be7f361b69d5f500d550161762af8227becc13afdf96fd02ba7ad5074c8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:49 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:42:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:49 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:42:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c558408ac9a8ebe2e41eed9b1ce1f5549bcc6e8019b31ee609b3d610fa74c2cf`  
		Last Modified: Sat, 19 Dec 2026 02:43:02 GMT  
		Size: 71.3 MB (71325841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:37d588bbb622f314bc8a22f1d131f71fe90ba3a90438cc59fc82831c1ad3e341
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acf297148c5061457b455e6925a14d1ce27de337b51b5322ac93be2ee6e724da`

```dockerfile
```

-	Layers:
	-	`sha256:cff212859b29e98af0a71c3e709c137a70b0b0c8b20995a8913688763d80b9b5`  
		Last Modified: Sat, 19 Dec 2026 02:43:00 GMT  
		Size: 9.3 KB (9304 bytes)  
		MIME: application/vnd.in-toto+json
