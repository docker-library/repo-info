## `clojure:temurin-8-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:e891eed9e3f6642e5aff8fe74328e6c8904993811ff07eebcb217cdfb2f780af
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:ff6c9e6c260c3073735fd098e38d1756138c1991e5f7a270beaa69a0bab62b27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.2 MB (187202787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1dd2671e7aa6b0ad15e4e6a5ea3ae03f781d0e39a4906e85c1adb99f6aa7f819`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 19:51:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:51:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 19:51:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:51:51 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 19:51:51 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 19:52:09 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 19:52:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 19:52:09 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:299c873f6c7ea01cedb3d685f9774710976f0641e34e4a5623b84673e0276ea1`  
		Last Modified: Mon, 30 Nov 2026 19:52:27 GMT  
		Size: 55.2 MB (55210255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60a7ab47829f7ca9fab0b79244e67e2bbea834a2b777fe10df8cad0545a01df2`  
		Last Modified: Mon, 30 Nov 2026 19:52:28 GMT  
		Size: 82.6 MB (82582603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9c3da0c13349743f733c89ee5a7914589a4f534b6d34d618fa33f7e900af420`  
		Last Modified: Mon, 30 Nov 2026 19:52:25 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:7d8898fe643851c20a022bdaa4507ef5d7e8acb0644b8b41bffff54df887a65e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7610693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61d03ad79e3dfa566fbae88f5e0e1a63b9066db7240896037ba53eedcdc57f90`

```dockerfile
```

-	Layers:
	-	`sha256:8dbb1289c047610f0d60417f05867d5efb0f2f6549634e7b9f771b7ffb681bcf`  
		Last Modified: Mon, 30 Nov 2026 19:52:25 GMT  
		Size: 7.6 MB (7596369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6587c05992a49c4c91595cffba9c7d0829a2642f34bab8d1790b395fc8aae42c`  
		Last Modified: Mon, 30 Nov 2026 19:52:25 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:62fdd0199c46c3fb4e43d53aa1c23ecb883656256eba830429433fddc3b842b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.5 MB (186488869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a565248eae4e7a5bd66cc1390dccd35fbd72e403500341f7829f09ec2991e990`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:04:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:04:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:04:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:04:18 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:04:18 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:04:38 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:04:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:04:38 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83c57a38dfb28e65e0a3ea0f0a9c02e8583e3d1d0f79b31b49cc6ebf1c31055c`  
		Last Modified: Mon, 30 Nov 2026 20:04:53 GMT  
		Size: 54.3 MB (54306553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58251af40cc93b1068923b2b5cc948f43fe8d2fa6573a5f7b2897df4d332e785`  
		Last Modified: Mon, 30 Nov 2026 20:04:58 GMT  
		Size: 82.4 MB (82411584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba841fdb4a38c02f279786b9aaad6e1ae7a3871b04c993b1a921b68817910300`  
		Last Modified: Mon, 30 Nov 2026 20:04:56 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:26741ad9557451396471cad1100c56cd378b8913865470555707134972e5c02c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7617903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:492e74f7d1b44b2b07bddf9bc3ec482454b5193629bea70b54ed10eadf5bdfee`

```dockerfile
```

-	Layers:
	-	`sha256:95731617e0d476a85defc36345b466f39a1a7ef2a8613c7fc2f897478df79f59`  
		Last Modified: Mon, 30 Nov 2026 20:04:56 GMT  
		Size: 7.6 MB (7603462 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:653f1e86aef2e5da0d5c40fcd9e6cdf632ed8fff4bce83e612331f05b8aeb800`  
		Last Modified: Mon, 30 Nov 2026 20:04:56 GMT  
		Size: 14.4 KB (14441 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:4f74d1040e8c07b928f5deda4c4a923444b7cb28801ea200268cb85b899f0bef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.9 MB (193940958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ccf319670e855a5a14906084e73967bc67519fb522b931157db0bb0e02f5a5f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:42:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:42:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:42:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:42:18 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:42:19 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:43:22 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fab7fc39017fba5491163604143f6da49ecf28c513bcdf5dd5aa99676de3f75`  
		Last Modified: Mon, 30 Nov 2026 20:44:18 GMT  
		Size: 52.7 MB (52706494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f36a29dd781497884dd2b620f2d7867da9f052562f0d4a621f6c1ae796c9c977`  
		Last Modified: Mon, 30 Nov 2026 20:44:19 GMT  
		Size: 88.0 MB (88003974 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2832d0a36dafe302d0d251275e3b1c148c04ea9e77035c5fe656d5dc2c249e0d`  
		Last Modified: Mon, 30 Nov 2026 20:44:15 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:c13bad9f194582f07972c60e927df2a62c1eef0d0e91576bc5969f4178b5d61c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7615751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4260f5f0c19239dc6bcc087ee89b0b577560f3811098dd09360bd4588e526ea`

```dockerfile
```

-	Layers:
	-	`sha256:dcd686bb0ea118a30cf57375de01fa9942a7c51cb14d5550f57674ec26aeb357`  
		Last Modified: Mon, 30 Nov 2026 20:44:16 GMT  
		Size: 7.6 MB (7601379 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4687a287f5be10bd3069c2e4d34a334717e7e2c1ef8b4417e86b69c13b91af5a`  
		Last Modified: Mon, 30 Nov 2026 20:44:15 GMT  
		Size: 14.4 KB (14372 bytes)  
		MIME: application/vnd.in-toto+json
