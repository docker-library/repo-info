## `azul-zulu:25-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:9038aee4bd416121f25f1041ef3b7406d498811354f9113f1efd5f571355b77f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:25-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:174743962e2c0ca89c71ea434a52be0c6f6bd44103f2f1f968de01562985a1e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **214.1 MB (214134297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3adf5425d6cb33de00bf7c1d0e4936af5115e816f5649601eabb2e1bf2faa327`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:30 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:39:30 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:39:30 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:39:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
# Sat, 19 Dec 2026 02:39:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f0a33e4d9cf070a4f8e14e94ce7ab0eace3226d58471da5457584021b5efc6`  
		Last Modified: Sat, 19 Dec 2026 02:39:48 GMT  
		Size: 184.2 MB (184204482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:505c8133fb06053825bbaffb3b9ce9b0b6fec3acf9f162a30dd7c5bcabc144e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0d3034f24ade92f5d2ff478ce4b9aa34b73e6723b2ee02517a90fcb2d562a37`

```dockerfile
```

-	Layers:
	-	`sha256:c4996e926721784ef6a2435ece8433bf03929bdc064b5f453f858b09f4ab3ace`  
		Last Modified: Sat, 19 Dec 2026 02:39:44 GMT  
		Size: 9.5 KB (9509 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:25-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:4c608b2e552e524858c201fa06be959b41de78fef639c27f16f9189d44cbf4d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **213.6 MB (213602213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d01daa7494fd6e6171c0b887a4faa448f1d7c9db85119f63aceb89f6f45aa93`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:44 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:43:44 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:43:44 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:43:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
# Sat, 19 Dec 2026 02:43:44 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa1da910ee18b91faf845bf8da535975e03a597d8a8078938b5f36a767bdb3b3`  
		Last Modified: Sat, 19 Dec 2026 02:44:03 GMT  
		Size: 183.3 MB (183317922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:a48bf2e11bd5b489122cdf2b396f9d278cdfe0c20be56d6d92b1ed700d1fdcd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46c8c11d70141f4aa534caa6cdbc379ddee29619802b5cc12bb61169a2ad4d45`

```dockerfile
```

-	Layers:
	-	`sha256:4449a6201f1a4f577259190dd3bc03df3a564c7ac602e9aed0f4380ac66c6fad`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 9.6 KB (9626 bytes)  
		MIME: application/vnd.in-toto+json
