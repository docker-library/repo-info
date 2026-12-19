## `azul-zulu:11-jre-debian13`

```console
$ docker pull azul-zulu@sha256:7faefff16f8cde0393ffbbc2dfa373c30b298dd5ba65dc721fd6a56a9554619c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:11-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:220db474c67ef1c31e5d16d7e8fffc8871998361d8d03143d787080b27c83f1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.6 MB (96641849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8824b4cfc7f0dbf355de23887d5e4a9e99b322f905d24266bac9bbc32212d9ae`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:37:27 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:37:27 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:37:27 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:37:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82603b9e44180c7d881fb9b13d89c11e854515d68b0c4a38c5969d50f6d61d`  
		Last Modified: Sat, 19 Dec 2026 02:37:39 GMT  
		Size: 66.7 MB (66712034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:679feed080ccaaeb5e07f5d8e5568dbc9ddd709528248ebec076894b376c072c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cdc7ea3a0dad6242b14ede9279c27745459e2a5cc5cd59ccc9fa3005a6e0b95`

```dockerfile
```

-	Layers:
	-	`sha256:27b0ed1d084b04fed6fc5743fbfb831dc1d2808136b5f472171871bdfdb19d29`  
		Last Modified: Sat, 19 Dec 2026 02:37:36 GMT  
		Size: 9.2 KB (9200 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:11-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:3da8d3303d19a9bd4b2ed8b26dddeaf362e76111aeddb1f4a575cae0d8dc16a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.8 MB (96809876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0228325943752aa5db2e3a9ed1f8bfd320d8a92c6b97677f1f7748f3495f420b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:02 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:42:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:02 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:42:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:960240c17461f8dc895b45fca8d7b1eb031ba401b68d499ae26ddf8703f9628e`  
		Last Modified: Sat, 19 Dec 2026 02:42:12 GMT  
		Size: 66.5 MB (66525585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:76d5674df1fd028c69f337df1c301d7216b6b22395b90fe38e0ddd411d452a2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d893759a827e38fd963b7c1c20d79eee60b5f64d295ad23feb6757882d712ba`

```dockerfile
```

-	Layers:
	-	`sha256:63be9fd825b0be27f44ffae514928e1be2427478319426cc6cd53843ff083580`  
		Last Modified: Sat, 19 Dec 2026 02:42:11 GMT  
		Size: 9.3 KB (9304 bytes)  
		MIME: application/vnd.in-toto+json
