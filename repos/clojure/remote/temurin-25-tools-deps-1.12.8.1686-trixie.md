## `clojure:temurin-25-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:b57d88653e37b06b08e5f16053d907eedae9662ffdb89755a20e2075f9c3ee0a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:e55187960953ac8bfc09410b15e34385995c2acbd910683aeaaf2032c806a491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.7 MB (224714407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f346a58f3c3a79dd94d4714f414b6f34dac35baae71538c6c6e086f5185bc3e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:17:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:48 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:17:49 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:18:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:18:04 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f5cbc8ae814d83d398d2ba785f58c939c2626b01c08a53358ec4e7d03dd44a`  
		Last Modified: Sat, 19 Dec 2026 03:18:53 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f2bc55eaacd492e0baa963e7b1f66b03fafb53ead33a7a1a19947202e481ff2`  
		Last Modified: Sat, 19 Dec 2026 03:18:52 GMT  
		Size: 82.6 MB (82594921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccb714f8e8fdaaeba8ef943552cd4985a0a1e6c5f4896a6f82775cec47c132e9`  
		Last Modified: Sat, 19 Dec 2026 03:18:48 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4f5b3d385a5833331042db9789d88e501e4ffb2e097258c9f8c4f58841fcf1f`  
		Last Modified: Sat, 19 Dec 2026 03:18:48 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:c56de6812bad1f0295647289c5293dd2eff6f91a9b26814e8baa52ec3accb4fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7504013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:632561af299bb637b514f2061835b30f8400f89ea4b5446c20e763f79d5d6c1f`

```dockerfile
```

-	Layers:
	-	`sha256:28a59d837db310381fa45263c071593b8fafcde79fd054d925a9a4d44e9a92ce`  
		Last Modified: Sat, 19 Dec 2026 03:18:49 GMT  
		Size: 7.5 MB (7487444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14be6958fc63fbeb62abcfd2d24e3dbd0d41bd7d594adb22910cf78fa5970c63`  
		Last Modified: Sat, 19 Dec 2026 03:18:48 GMT  
		Size: 16.6 KB (16569 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:341092ef4227d696ca9c7dd5a775cb142462018dfd1733259cd9553729398dd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **223.8 MB (223838380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ede1a4bbd9a81c7ee21ea3b377667794bd9aa53ea97c62d123a9519118e7d2a9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:27:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:27:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:27:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:27:02 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:27:02 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:20 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:27:20 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:27:20 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:20 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:20 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0338c2e03cc707b1f4bbf33101e2a5626ee6f1f34e919edc72cae224225ae9d7`  
		Last Modified: Sat, 19 Dec 2026 03:28:18 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddc28a87f1bd3b5f1db2bef23375cf801808e2026bfc5bb05d621d01a2bdc86f`  
		Last Modified: Sat, 19 Dec 2026 03:28:18 GMT  
		Size: 82.4 MB (82414878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb94a04fdf28e07962ffd3c88c393facbc8e2742afdae583d122383cdd67cb85`  
		Last Modified: Sat, 19 Dec 2026 03:28:14 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7da967973f67fead816cc0d253268ac5af0d75ab3a229608d57215055e1b3bd`  
		Last Modified: Sat, 19 Dec 2026 03:28:15 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:3866466ab314f5d778c9d1854b3c2cb3e7d137a0238bbbda9e21a51c60ff5335
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7510597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b57a4d779d64c3b1ec187d31f41670ee50326c30ab5f9da60651034033a93f20`

```dockerfile
```

-	Layers:
	-	`sha256:b2058e1c9d82f604dc87bbe8ff65f943580c46b089e89ab9da48b65ad5dcdaf3`  
		Last Modified: Sat, 19 Dec 2026 03:28:15 GMT  
		Size: 7.5 MB (7493886 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93a1512029b9455fdcaa147285d0c601dd84820defd8780427d78447864f89c4`  
		Last Modified: Sat, 19 Dec 2026 03:28:15 GMT  
		Size: 16.7 KB (16711 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:7fffac8d478c4022cec8af4f557471865af489f2007e12509563f7ff0961e7dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.5 MB (231454055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c0d029b1df418a0cb429f02a19ec5f833e565d3dc2567b9403a348becdba10f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:46:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:46:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:46:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:46:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:46:06 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:55:49 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:55:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:55:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:55:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:55:51 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41861245e266c8f3b3e3c9de9c15ee15592af66d49f4fb6f037851e7dbd53a07`  
		Last Modified: Sat, 19 Dec 2026 10:50:34 GMT  
		Size: 90.1 MB (90119608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd27817577a7537e03b9a9ec75bee1c975862ed26935d2c1cbcf244d773999e5`  
		Last Modified: Sat, 19 Dec 2026 10:57:33 GMT  
		Size: 88.0 MB (88019909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41b8baaa10259075da94bbba07476593983cb399ced605d39db387f716dc263d`  
		Last Modified: Sat, 19 Dec 2026 10:57:30 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:252acabd015bffc709aa4fa73f11f8c6191c4df5c1b80eb96f7a4b782a8b39eb`  
		Last Modified: Sat, 19 Dec 2026 10:57:30 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:e1ae65c8baa4989bb02cff3ef90b5b7d3088b573fdfcbccaac6a2af509cc6f8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7490239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b4dcd29f639327cd143372adb78ac375e987ea3f036a18e9ba910f4b5cf1161`

```dockerfile
```

-	Layers:
	-	`sha256:f2f153f31d1410f4d715e5313f632a0f593162f66e5a8603e144f042c72da65c`  
		Last Modified: Sat, 19 Dec 2026 10:57:31 GMT  
		Size: 7.5 MB (7473610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dae712010433080d69d608814bf86f5875438f35f51a275655529f09aeead5dc`  
		Last Modified: Sat, 19 Dec 2026 10:57:30 GMT  
		Size: 16.6 KB (16629 bytes)  
		MIME: application/vnd.in-toto+json
