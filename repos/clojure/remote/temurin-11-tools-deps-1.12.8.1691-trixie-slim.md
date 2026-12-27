## `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim`

```console
$ docker pull clojure@sha256:a9610b3f883022cbe42248a941023e1852ea7089e5c49abf2ddd03ff9dfca881
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:75f626b80fc8b28f9e2291502c75eb727a69df1aac8f73985c65f4d00d5f754f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.4 MB (245441712 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ad2d7d4c7829d272dd85790fcb19c63824b02d836635b79e40d01c48ba891b2`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:11:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:11:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:11:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:11:22 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:11:22 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:11:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:11:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:11:38 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26c9225ef1df21361f23660d64fb1c123ff14f8d11865637b84ea724d62484d4`  
		Last Modified: Sat, 26 Dec 2026 23:12:24 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e303f0b5e3e2ac2ee624386bc76f4a325a897a08b44b15beda8c7e9719539d83`  
		Last Modified: Sat, 26 Dec 2026 23:12:23 GMT  
		Size: 69.6 MB (69565473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:094c037d881c45f7cba80f6629a01c2d6db6a2f6c4b7fa107e9493edf84b6500`  
		Last Modified: Sat, 26 Dec 2026 23:12:20 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1eddf511b373938530ed957c6e19c00511b0ff1caf8a94145bb127993540d77a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5337544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29d05affd94b2decd86caa3b577dba6d291f553b30f03fec3f84a8d832b84662`

```dockerfile
```

-	Layers:
	-	`sha256:d873d1a7f63e52916aff5da2e95b772612240e3e8bd5e117664c553fd858c629`  
		Last Modified: Sat, 26 Dec 2026 23:12:21 GMT  
		Size: 5.3 MB (5323147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d7aedbb4f5756947398ea359b94a1dec1d8b3c29653ff817e77b2149cc5bc87`  
		Last Modified: Sat, 26 Dec 2026 23:12:20 GMT  
		Size: 14.4 KB (14397 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:211e408b1a9c45fe78ab7c6293ab305a839c2cee91b8658ea36ab9fc2dcadbc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.3 MB (242342108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65d80331b64743a1600071438ff43c5e46ad4d8509972f2ee14096e4147e25bd`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:17:51 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:17:51 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:18:10 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:18:10 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:18:10 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dba263fcc464d78c8ebef4a965044802009f4de54cde1823ac55f61d0ec47bb`  
		Last Modified: Sat, 26 Dec 2026 23:19:03 GMT  
		Size: 142.7 MB (142664286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a79523ab8c09de27eef3ae2745c402f0dc25c0a0e5c80bde9804e184ba25244`  
		Last Modified: Sat, 26 Dec 2026 23:19:02 GMT  
		Size: 69.4 MB (69392887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:250d1ba6f98fc4bf14877e603c13741109e1038ec277312f5724d56462b0d5b3`  
		Last Modified: Sat, 26 Dec 2026 23:18:59 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:90cc738c42bf94357544b1939e7d0cb58621189a7ae0f1aafd9461e3a5617ea9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5344069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:176df9bb0332d539238dcc286dcbb0932936965c0cfb1447e0e30fda6666abde`

```dockerfile
```

-	Layers:
	-	`sha256:9650f344eb4c5597af14d72c13c526201ca280ca625a54872be807f7adc052b7`  
		Last Modified: Sat, 26 Dec 2026 23:18:59 GMT  
		Size: 5.3 MB (5329554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2cdcd59e9938885990e5ae92778db31eee0f7717d96acbf425a03d43dcd98739`  
		Last Modified: Sat, 26 Dec 2026 23:18:59 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:d3ab3796d65e74895184e957607c4b8041a67658cc5e6a842f0cd8a931313f83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (241039789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4872450b40ddce2db8000b7b24199c5fee10fe69acb71c203d83d2a8a558d360`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:08:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:08:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:08:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:08:23 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:08:24 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:54:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:54:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:54:15 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a83c65270ca7d0fe31c76f4ebd05fc487bc5a2b2b30c64aef3c925ec44058`  
		Last Modified: Sat, 19 Dec 2026 10:12:56 GMT  
		Size: 132.3 MB (132316753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cccccd349cd7869bb5dfe0dbdf401a5311b6e665ac7acf6f7be9f52b58c25d1`  
		Last Modified: Sat, 26 Dec 2026 23:55:34 GMT  
		Size: 75.0 MB (74984053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13a081e93d069eb24cde55c78963e8cf940bc12b3bdab8d37ebba3e6e030782`  
		Last Modified: Sat, 26 Dec 2026 23:55:32 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:89096eb4a3de059d4433fdd78f3d7faea1314743dbe2ee85f57c39490cac6434
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5339434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27583492a74a9fbbb2c8f75ffe3c930cb902562f1cb5860c9da8d04bafd74293`

```dockerfile
```

-	Layers:
	-	`sha256:f10dfb32101cb230688ddf8dd694e3fb8e2e44b5cae15e1f08566e9440efcf7e`  
		Last Modified: Sat, 26 Dec 2026 23:55:32 GMT  
		Size: 5.3 MB (5325945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9575461efc427962b19499095cca2762dd160ef59fa1c7041eeda196777a380`  
		Last Modified: Sat, 26 Dec 2026 23:55:32 GMT  
		Size: 13.5 KB (13489 bytes)  
		MIME: application/vnd.in-toto+json
