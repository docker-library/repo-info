## `azul-zulu:26-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:ed55865145caa13ff8e148dce3e8b761d20155ee12c14131ee4e790844d196fe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:26-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:297a0d19012924ba5b3764404774630ee1b2f98d4a3b236d741ece2cb86c1790
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.4 MB (217396775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9418614b5869709d9751c33e3787c79a9ebc9b987892f99a2bd9bd6d15d5d60`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:14 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:14 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:14 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
# Sat, 19 Dec 2026 02:40:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b4536057c6d5a83d3f9db607bdee3042da36daf8956695f585193fa91bf269`  
		Last Modified: Sat, 19 Dec 2026 02:40:31 GMT  
		Size: 187.5 MB (187466960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:bbe6e5f62355495677b291f1246d43ad77206682948dd74163efd61d0d1a2c57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d023c960ff34ba8bbca026f48071aeff576cc3dbfeebf6db9e8f76330926a2a5`

```dockerfile
```

-	Layers:
	-	`sha256:9b243e5a3e59e464fc464ba1235df31344d8231669725ca4833383fca340844e`  
		Last Modified: Sat, 19 Dec 2026 02:40:27 GMT  
		Size: 9.5 KB (9510 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:26-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:e5f32a9e27a11c3adfe4a470e76227963989cca262f8589ef78e1982cd80aaee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217456585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eac6985f14a59082a8e7b26890c4d17a57e0e9838e830cdb1312985d758107be`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:19 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:19 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:19 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
# Sat, 19 Dec 2026 02:44:19 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fa9a9020c6aa26ea040c612bbea4bf66efe68d2e77d7cd95f1e2cee0f036d85`  
		Last Modified: Sat, 19 Dec 2026 02:44:39 GMT  
		Size: 187.2 MB (187172294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:3ae0da7406f2210f402ebfeac9b488086e68e9526bc5c2ea7440eba09d043373
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c294971093eeacd70f3c67658a6a8f8b73852120ebbdc6ba32d1526e46d0e92e`

```dockerfile
```

-	Layers:
	-	`sha256:7b458e34a05cc7927ac5c52b19a855ff29f818e9f9bd183bad50542c2a02a51a`  
		Last Modified: Sat, 19 Dec 2026 02:44:35 GMT  
		Size: 9.6 KB (9626 bytes)  
		MIME: application/vnd.in-toto+json
