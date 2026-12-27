## `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim`

```console
$ docker pull clojure@sha256:229a90b3167ee23fb410910e408cde7e2f6f515fc751ef1dfb84ab394529b217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:331e2ed8490938141c7581273bbcf7c8386f8c575ed7c10845ccbcc38cf3038a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.7 MB (154706480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8307b633bcd2d33074a0f020f6b6e9620e8aa4b71e517cd670626bac380961a0`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:10:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:10:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:10:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:10:11 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:10:12 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:10:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:10:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:10:27 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17655aa66a06d0ce4584f0f0289e6f4a0d736cc50e96bd0c7c1c193de0818cfa`  
		Last Modified: Sat, 26 Dec 2026 23:11:11 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dae51b46d4309ec856b0bd6f22704bd8e4535fea68ab294c254123ad4c1a60b7`  
		Last Modified: Sat, 26 Dec 2026 23:11:11 GMT  
		Size: 69.6 MB (69565767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d724c008759bbafb4cc45b9d9b708c065c983a086d0aac419d9d6d5996958a5d`  
		Last Modified: Sat, 26 Dec 2026 23:11:09 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:deefcd6d82528c2e4b8d1ca04d0661d75046e38fb1810dd5f31be3d321429de9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5449001 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe2d6ad5dc2a25dc0297987dc30cc566a507a8314d203b1152d37cd610826f2e`

```dockerfile
```

-	Layers:
	-	`sha256:657ddb95c7dd3f8f0257d75d192526b0ae1567e412c91fb2ad70c2af61893622`  
		Last Modified: Sat, 26 Dec 2026 23:11:09 GMT  
		Size: 5.4 MB (5434619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b10d4bd138ea5f60cf598e16df66f9789c6fcb966f63570691b011ef230b70e3`  
		Last Modified: Sat, 26 Dec 2026 23:11:09 GMT  
		Size: 14.4 KB (14382 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:158d4b198ef55e33d1e0f708929c07f27987b5a884d70a2f1bcff2da37830dec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.0 MB (153984333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ef8c0b7b6d014e12430ecdea007097778228e0a204615545ae5be8da461e16c`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:16:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:16:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:16:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:16:11 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:16:11 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:16:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:16:29 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:16:29 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:773a6b67768b810cd7435459c3ee973737a9795324728c5afb26e08b35d0368b`  
		Last Modified: Sat, 26 Dec 2026 23:17:26 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:067c3baad1aafb2a28ae864cc70f682c0c29d5311e15ff7c0a4dd39536879e75`  
		Last Modified: Sat, 26 Dec 2026 23:17:31 GMT  
		Size: 69.4 MB (69392857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da8be6ea67ec9ecc24cb9ea6d4781ea91d225e2e41b9ab234490532938f3f09b`  
		Last Modified: Sat, 26 Dec 2026 23:17:15 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e76662c267a8838b5a104d1c9b477dc6453db61c3906f317194c9cbce5085bbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5455608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fc516197d38f98c956831ad7165ef282e8809e578d92bc4277894107e3415d3`

```dockerfile
```

-	Layers:
	-	`sha256:7d5a93e6bbe29c12b328528f14b45c7d75b89ec2232e5eefa36e30d4b45d07be`  
		Last Modified: Sat, 26 Dec 2026 23:17:15 GMT  
		Size: 5.4 MB (5441108 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a5b37ad141872e1bdcb49dc6faeb39b1ac3b6c3f55a5ab65d11019e52cbdd06`  
		Last Modified: Sat, 26 Dec 2026 23:17:15 GMT  
		Size: 14.5 KB (14500 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:4b5af39eadcab3994e5b45454f89384ef3e7fe5b710c84bbd4b0e94ab1f86c48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **161.4 MB (161429616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be19f878e1de92dff40f8e53abe0cab2ec1842a398eb1ffc5b1e5326dc28f65a`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:00:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:00:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:00:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:00:39 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:00:41 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:46:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:46:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:46:57 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01a265fa08d8ddec895e231838f2b5841a03093ad95bbd6871bec6c2f379effc`  
		Last Modified: Sat, 19 Dec 2026 10:03:26 GMT  
		Size: 52.7 MB (52706498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbf785ffa58b4b063e739387c290ad082b03ec85bb688feb9b3f53c50d2f6aa0`  
		Last Modified: Sat, 26 Dec 2026 23:48:39 GMT  
		Size: 75.0 MB (74984136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b595dbaaecb526e083583ba6cb2ccd92aee8cb2ca185abb827f8050ccf71f21a`  
		Last Modified: Sat, 26 Dec 2026 23:48:37 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c346df876e336fbe4d9b4060b082d779a5232d71843fa1477d6b0a77583c8b60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5452934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8079e556aa5c791a873382bcc6a546e44c0f7a29112f0b043a1618ca29621a`

```dockerfile
```

-	Layers:
	-	`sha256:e9d9214ab71d6df4c7c8d1869c1d0876549418f8ee90b4a4940345a50f89df6f`  
		Last Modified: Sat, 26 Dec 2026 23:48:37 GMT  
		Size: 5.4 MB (5439459 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d70c82f38f6a8befb22eda6756fbdde33c5dbb5af883af2a52824c3729da6272`  
		Last Modified: Sat, 26 Dec 2026 23:48:37 GMT  
		Size: 13.5 KB (13475 bytes)  
		MIME: application/vnd.in-toto+json
