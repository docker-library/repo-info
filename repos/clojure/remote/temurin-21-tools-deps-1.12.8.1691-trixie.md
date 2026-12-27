## `clojure:temurin-21-tools-deps-1.12.8.1691-trixie`

```console
$ docker pull clojure@sha256:5d5f67197f73133a67506ae794dd75ba9c60f83d18119833af7adc54ca863582
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:8f9c067c95e69238029c3b44bc9912e22f0d8815616e6af7f8a7f566a8cd463c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **291.1 MB (291112599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:160228fcad257b510da17871235c954280b5f0efc951822771395a08ebc0d19b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:13:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:13:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:13:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:13:25 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:13:25 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:13:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:13:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:13:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:13:41 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:13:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3038569da10e9d7f699a3a27a0eaa41b59f13d872ed778d3063afec14e8b7e2`  
		Last Modified: Sat, 26 Dec 2026 23:14:27 GMT  
		Size: 158.4 MB (158440937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29127115ed06b4cbca8943631e8ad8d91c6b05b4c250fefc2708e1ba7a70c0a6`  
		Last Modified: Sat, 26 Dec 2026 23:14:26 GMT  
		Size: 83.2 MB (83166130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07b234a33c98561ce90b87f5b429e4d7905439ec04f2cceb16c26af156ac4cdc`  
		Last Modified: Sat, 26 Dec 2026 23:14:22 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:517e85fb208725947b7dae8f7332d96ce0486120c7509848d280be7af65c8025`  
		Last Modified: Sat, 26 Dec 2026 23:14:22 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:eebb4e54d9bac736cfc918c3d52fb7ed06d74a5d29bc3db711c00ff7028a8925
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7535293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f808ea643422c2d003668198edc027ad0006785270da73d3effc1cd44220953c`

```dockerfile
```

-	Layers:
	-	`sha256:c6efd386129ac7998cc2a8104321e96a2b2393c1bda6e63803aaba6baa447b9a`  
		Last Modified: Sat, 26 Dec 2026 23:14:23 GMT  
		Size: 7.5 MB (7519385 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b8acdcd7896eaac2dd8cf611c0af3e2255d9d9ad4e7e258cd28f2ac46759fc3`  
		Last Modified: Sat, 26 Dec 2026 23:14:22 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:19d3776f952acc72ed617b7eac8b31ad54f1a8a009839f150aaa531e671a67d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **289.6 MB (289589766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f9983baaee11d23bdb6f26239b7f39ea1d0b53b90576551e1c12748bcfd6d34`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:20:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:20:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:20:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:20:22 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:20:22 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:20:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:20:42 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:20:42 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:20:42 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:20:42 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a3a347fdc27f89dd4d4a81f6938873e8b14ba83823b7f33211d1fd99202e7`  
		Last Modified: Sat, 26 Dec 2026 23:21:35 GMT  
		Size: 156.7 MB (156720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84a0e5af449ad68743a8f51e17a1594de996e297a91f0cb9bead539c0cc1c2c`  
		Last Modified: Sat, 26 Dec 2026 23:21:34 GMT  
		Size: 83.0 MB (82999487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04b5c0386b29e9374fb9f925f8177068d03c1c9cf974327aca6438077c3e8cd6`  
		Last Modified: Sat, 26 Dec 2026 23:21:30 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a45e41f99ad75fd9bab99fd158ef534cedac0068f95b31bf4793480b8761ce27`  
		Last Modified: Sat, 26 Dec 2026 23:21:31 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:7f600da84acd5f3dd2d32f010b90d460b139747ed2f8208b664e830b5f63b71c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7541832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:145a6f3fec1788e598cf6ac97d99cdbd141e560ddce623269a4c0fbbce8e2d9f`

```dockerfile
```

-	Layers:
	-	`sha256:9064ff84a370ddf8d2963cac227592ba997bd76d3612a9f385c517ad48fb4ae6`  
		Last Modified: Sat, 26 Dec 2026 23:21:31 GMT  
		Size: 7.5 MB (7525806 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a524c1d2ae4762687312699b8ca125ed96e78ed5418d5272a04574983a3354d5`  
		Last Modified: Sat, 26 Dec 2026 23:21:30 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:5f19af574416985f292b5deab4f85d9186b32e3e32d040efe211d9d69288aefe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.5 MB (299490571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dc02543d22199568f5acd125e584acc3d2b9425a76aac409c540ca46042e073`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:34:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:34:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:34:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:34:34 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:34:35 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:08:01 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:08:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:08:03 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:08:03 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:08:03 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:015363cf052d7d2c71d4cd159e5a755f814495854dc235351e14eb4aa738e7d2`  
		Last Modified: Sat, 19 Dec 2026 10:39:14 GMT  
		Size: 157.6 MB (157596455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:422d410852abe58390abe21e39c681e5bc8c845078946019448819a9223cd861`  
		Last Modified: Sun, 27 Dec 2026 00:09:42 GMT  
		Size: 88.6 MB (88579574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6476b8e156d5645c2ddb265d5c93961c24cbfc899ae290d2042c494b5aa9eed3`  
		Last Modified: Sun, 27 Dec 2026 00:09:40 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a0803505ac9c2e337bbd300e753bfa276e40babf61fa71f36dc84a1153d8c3a`  
		Last Modified: Sun, 27 Dec 2026 00:09:40 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:192f3ddda314629faed7244945553bb8c7c6ca3c657ce20307fce307e9f1f99f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7537843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c89920a31e71c99841cb1e89c5051941a1f6e401c333482d3e62bdb1864a883`

```dockerfile
```

-	Layers:
	-	`sha256:19c5adb1248c69d9df251ca26e2d4adea5d5328df67e4b30e6fe184568289824`  
		Last Modified: Sun, 27 Dec 2026 00:09:40 GMT  
		Size: 7.5 MB (7522842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d79868280b35c1e4587a1bb5b39d083606a1849f8b311468281c453dc2c7c5e7`  
		Last Modified: Sun, 27 Dec 2026 00:09:40 GMT  
		Size: 15.0 KB (15001 bytes)  
		MIME: application/vnd.in-toto+json
