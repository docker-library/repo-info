## `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:a1c72a1c2a0293c452c57436941b8c9224056e4af58c40352b20d73cf4ad3a18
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
$ docker pull clojure@sha256:28e7b6a0fd8302108da819dbf920b05b8898f7c845dd2ccd84bbbbd5cc0abfa0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 MB (240872654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86bea52a9cae2e8a6cd1660d2713692472b9a56e00eb7624ca9d13bba318d77b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:32:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:16 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:16 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:32:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:32:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:32:30 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:32:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a635ae6c96147992f307c4969fb676eafa8f627f0ea7d76d57f8e445b7bf542d`  
		Last Modified: Wed, 02 Dec 2026 06:32:51 GMT  
		Size: 146.1 MB (146114254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:557cf2b4438f8c10c4d543c1a97663e135237a941ef0c3797b494830612ce7ef`  
		Last Modified: Wed, 02 Dec 2026 06:32:50 GMT  
		Size: 66.5 MB (66508903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:449e5f0cf336c398f3c464d5475197185fa7d242ac754fadd49ebb69c47d75ed`  
		Last Modified: Wed, 02 Dec 2026 06:32:47 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df3a7d635e2a6bdb47c2850fd9cd0f0ddea936762857f0dd2682d8ec720cdc92`  
		Last Modified: Wed, 02 Dec 2026 06:32:47 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d51c2e87da7637f602d37fbf7e7a5cb8059f2cadf402a6809ddeb68585f0ed33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5134122 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ce3f482702a72920e1b15c8a40ac4479659a22aae8acc82982675f97ac286ed`

```dockerfile
```

-	Layers:
	-	`sha256:16f01240c9d70d8ba5cf6032a5ca3e7e832e9d9766d929b619a02388286654aa`  
		Last Modified: Wed, 02 Dec 2026 06:32:47 GMT  
		Size: 5.1 MB (5118133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b679f33b66d6121e354b94a5e7fd7fc5243c75c7add3c683eddc84c18a0143f`  
		Last Modified: Wed, 02 Dec 2026 06:32:47 GMT  
		Size: 16.0 KB (15989 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:54a6ecdd695947a810e94a88164989cb426b5aba336946d07253488b5b04e4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.6 MB (239637530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09451da95c7ce5339130924d4e8ee66290b5daa5d5599214d66bd89faf64216d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:32:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:57 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:57 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:12 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:12 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:12 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:12 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:12 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ca3d53a383db83beac24e8ffee4ac7396cd57c5fea13670514f2b39bc220630`  
		Last Modified: Wed, 02 Dec 2026 06:33:34 GMT  
		Size: 145.0 MB (144994560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e93b632ac3947ca4b0489e04e100dd197e387557168a6c8abed6350fbcdaa5b`  
		Last Modified: Wed, 02 Dec 2026 06:33:32 GMT  
		Size: 66.5 MB (66497125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68325ed71c05ccfaab1fc6354cc3003bc3c162b57b4a63f4a9d3f33fc6a221bb`  
		Last Modified: Wed, 02 Dec 2026 06:33:30 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67d843c7d52b3ec559b89678e551d3884edf99f38ff5322c65004ed87857f4b`  
		Last Modified: Wed, 02 Dec 2026 06:33:30 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:63c707c1733607a3fc6a10543b013ad180ceb42fe53cf52698d2f1a71c2ee382
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5140002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20da0b43dfb9182622c7e5be44db1045f54b2bd78df13d5f76d473088d3a82f5`

```dockerfile
```

-	Layers:
	-	`sha256:4502ccd9085a37a9e05549f4860266902c679c92bd664751e2125535d233e877`  
		Last Modified: Wed, 02 Dec 2026 06:33:30 GMT  
		Size: 5.1 MB (5123894 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09f5b8be0915ab16678410f18e19b337fd03b81670d9d73e23e193753ddbcc51`  
		Last Modified: Wed, 02 Dec 2026 06:33:30 GMT  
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
