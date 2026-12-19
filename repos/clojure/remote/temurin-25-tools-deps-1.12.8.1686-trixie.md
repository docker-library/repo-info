## `clojure:temurin-25-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:d2f06908af5a83e4087d1ec1b7647702f353d5db6828ef34d0ca7a78af2fb316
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
$ docker pull clojure@sha256:a26b3d1fdadcecf5db0b3ddbbfeb83322f765240deac099ecacd72f984b4dcbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **235.2 MB (235159577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98515cab8c12143f9a70283911ae3d229c889ea365d6ebe6e51fa355e24df77e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:42 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:25:42 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:48:44 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:48:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:48:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:48:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:48:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039c5215aa7e341edd1ff6be450510d966477b32bbbd234e43e658cf751b5405`  
		Last Modified: Wed, 02 Dec 2026 08:29:44 GMT  
		Size: 90.1 MB (90119604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61dfffd4f1767aadf6ab70735b07f1c67b8071044fa44ca6628cbaffcff7f75b`  
		Last Modified: Mon, 07 Dec 2026 21:49:34 GMT  
		Size: 91.8 MB (91808588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:437c8ec4d906558ced6142493868161020c9b5deccc15bb6eea7fd17bc3e80f9`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f65b056aa875808426deed6ad17f1e2a963c16a903e77dfd5c58177f7db8169`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:755b457b30ec72905b3bf099c8466d4a4fd0930eb792c971eb485df1250f0b22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7446592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff8071ab571c9ab81aab5ae2ad25cf247ab152fde4433ae9a4c2a6c022d9cb3c`

```dockerfile
```

-	Layers:
	-	`sha256:f41c91541851e3a94a4afd6f48ff3db1d94f5107158a3457d450c1e6bcc2a205`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 7.4 MB (7429963 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3709b640610acf9f9fbfbea060cee8b261f07d45d0d70c1b041cfc28996cebd7`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 16.6 KB (16629 bytes)  
		MIME: application/vnd.in-toto+json
