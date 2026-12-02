## `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:a02a40328af6bb55e30096f7d255d4b28e7c2bdb28748702719465409c71435a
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
$ docker pull clojure@sha256:fc0a1b911397375db0344d8ae18b522c91adaa0105bfbd423bb0f29f4bdfbc34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.3 MB (249330248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a12fc21b99f4152291a443575d820734d03d8d4e644c9fcb9194ef1a4dc0615`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:05:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:05:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:05:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:05:53 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 08:05:53 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:14:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:14:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:14:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:14:54 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:14:54 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfc66d53e448c1b9783176c3267003d741c89c1235ff0fa6e07724eb3a0f8c8`  
		Last Modified: Wed, 02 Dec 2026 08:08:54 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81930ac942180f242faafafaab1fd5391ef022848db4b7bc9ede52a68e82cf43`  
		Last Modified: Wed, 02 Dec 2026 08:15:31 GMT  
		Size: 72.3 MB (72342134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f6ff68cba7a57e2f0dd683263d55b90840e5c2a75bcfb0bca4079a787f76acb`  
		Last Modified: Wed, 02 Dec 2026 08:15:28 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61415a1907e5d3b4a79675c08fd383572c64ccc6233a82809dc0ce583c7c978d`  
		Last Modified: Wed, 02 Dec 2026 08:15:28 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:a505d07652c5008b49aed5d44c5758088beeb4aa5d78c68aeedbc937a9894897
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5138082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b02f3d797c270a6c3dfbb574f21f145a18abf5477e0dce7f76c738504fcc7d1`

```dockerfile
```

-	Layers:
	-	`sha256:ff5483480299805ee638b9d067d167e21cf1af91ae0d06eb84db2efe93d06b67`  
		Last Modified: Wed, 02 Dec 2026 08:15:29 GMT  
		Size: 5.1 MB (5122045 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0cab75042750c5480ff09868c8e34a95f0222cf4354c551db902ada95d3fafb5`  
		Last Modified: Wed, 02 Dec 2026 08:15:28 GMT  
		Size: 16.0 KB (16037 bytes)  
		MIME: application/vnd.in-toto+json
