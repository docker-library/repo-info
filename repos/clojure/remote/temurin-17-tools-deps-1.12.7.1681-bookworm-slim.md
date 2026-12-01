## `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:43cdf073f3426b723bfd4a8f6990f5b8874b22ffb84b8e2b65dee813d509206c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:5bbd550abbbcb8ecb2ff8f7369eeb8d19cbb1ab954847a3035aafd854fa951d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 MB (240871940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c1d8a88d90e36fcc14a9f9e6075d2709617ce442c883743d3c38aa753016609`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:12:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:12:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:12:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:12:57 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:12:57 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:13:11 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:13:11 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:13:11 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:11 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:11 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d0090e3d389dae4444de1b49ca32377ad16eb9d0c5904c5f26e132b830b9d9`  
		Last Modified: Mon, 30 Nov 2026 20:13:32 GMT  
		Size: 146.1 MB (146113422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ae45c9c1daf04cc23318a3d7a2b3e4764bf2f1efe1418144978202600b3c07`  
		Last Modified: Mon, 30 Nov 2026 20:13:31 GMT  
		Size: 66.5 MB (66509019 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6e6df71747cd14e25441cdf5046214029cb1c9de2a638418d95df156a5517c9`  
		Last Modified: Mon, 30 Nov 2026 20:13:28 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4b06b1755ef4693f4f2cf43bf2ee72edb86443debcadd61c1247cbf0ffe0a45`  
		Last Modified: Mon, 30 Nov 2026 20:13:28 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:13f34f2f57cacfc3073ed0c82bd531b26cc433a5d10f91bd9eb7d3ea94579069
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5134123 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bfaebf17d784ebbc9365bc899a5f558c11f7624cb380f773835baae84db179d`

```dockerfile
```

-	Layers:
	-	`sha256:c65f525f9fbf71b7da910745fddc06a6dfd4d4fb9d82acca2bf1be66477f0d69`  
		Last Modified: Mon, 30 Nov 2026 20:13:28 GMT  
		Size: 5.1 MB (5118133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f819280d4477f268978c8ef7936e9a5af7cd27d92720aaef62467ff397ee1de1`  
		Last Modified: Mon, 30 Nov 2026 20:13:28 GMT  
		Size: 16.0 KB (15990 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0f13a01797042ee6e9a9c635218e6baff80ce0690356286715781c9471956486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.6 MB (239638272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39f19f5f263c901df886ba0650c371f2b1e226ead938e83d71736c700fd456f9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:06:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:06:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:06:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:06:50 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:06:50 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:07:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:07:04 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:07:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:07:04 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:07:04 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8066e9a00367d02c12eb7a972c153bd76d65a52a16ae2a6b86c9f8a7ac88456e`  
		Last Modified: Mon, 30 Nov 2026 20:07:27 GMT  
		Size: 145.0 MB (144994538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a26c65e1e434aabab80fa61372a19897e2625c63c44a5c3df368e693c0f11a2`  
		Last Modified: Mon, 30 Nov 2026 20:07:26 GMT  
		Size: 66.5 MB (66497893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:878daf58435f1790be958eaf288a7bb9d4d852283abedbb2b8afbe37f4c940d9`  
		Last Modified: Mon, 30 Nov 2026 20:07:23 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9b64a2b5348b49b77d26fd3d31332141b6fc07e8fae0125c118f94e8392b8b`  
		Last Modified: Mon, 30 Nov 2026 20:07:23 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e65281b48418664b55b9bd1b44b95f9ab59f4816a33d04ad916a5f064bf3cb26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5140002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5ba71c378bdb164dd270b91d255fabdb6c9739c0252e5936a2f88f3c1ddda2f`

```dockerfile
```

-	Layers:
	-	`sha256:f926cb12498676fd7a486f039c750c56c1f5823f1e89531fcd84c5781f0a644e`  
		Last Modified: Mon, 30 Nov 2026 20:07:23 GMT  
		Size: 5.1 MB (5123894 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89e2e47b30f463585504316ef3bd91a73894ef6d0699a8520520e813c8e68a14`  
		Last Modified: Mon, 30 Nov 2026 20:07:23 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:128202cc80d2552e5b0f1b480b3480c5c4ddd955b27d281b6344e4b81ceb531d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.3 MB (249330431 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a12c82b5ca56fd1d2f13e3592c461d7e897ce7f858a719e3e0cb0749decef710`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 21:00:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:00:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:00:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:00:55 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 21:00:56 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:10:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 21:10:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 21:10:24 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:10:24 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:10:24 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:083f5d31bb2094b241934e4916b5d3f3df3796ebdf9926bd4f04727bb608154c`  
		Last Modified: Mon, 30 Nov 2026 21:04:20 GMT  
		Size: 144.9 MB (144893067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b26e522b693d69bf63ae6f75e18d5cef8b33be6c6899c7e29da6432f2dc1722`  
		Last Modified: Mon, 30 Nov 2026 21:11:02 GMT  
		Size: 72.3 MB (72342324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb61cdf7ac770ad91c4a5991ed26f63af169d2a3c4d805013653cbb141bf707c`  
		Last Modified: Mon, 30 Nov 2026 21:11:00 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8b05bf3e7d24a335ea7dc70986bd867c821a8b768216ea01db8d32a3a3250dd`  
		Last Modified: Mon, 30 Nov 2026 21:11:00 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5a083c0eb30c1c500ae2d9218f36dfe2c3afb05e04443a658e096702fa2f4c29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5138083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98d488f6e51bbf83d86d3650393c16b14c41870535517b6bf991378fca7350f0`

```dockerfile
```

-	Layers:
	-	`sha256:2cff039f4b1a3640fb549b54d28ba62441cd42cb83b1a80e6ce4df38d67733c2`  
		Last Modified: Mon, 30 Nov 2026 21:11:00 GMT  
		Size: 5.1 MB (5122045 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a964cbf7dadbfa3d0e9f720e52d33a67c5131ba301c6a9b91ee358ed1aaf36ce`  
		Last Modified: Mon, 30 Nov 2026 21:11:00 GMT  
		Size: 16.0 KB (16038 bytes)  
		MIME: application/vnd.in-toto+json
