## `clojure:temurin-27-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:a41b4f8d480bef052305b2f2f1885d19b4ab2439031548fa70f33d23b68e417b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:ab8905de4b6b0505679179c894e6ca1eaa59764cade5f14686952defc8523fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.6 MB (225643080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7724c650974563602f3f95be2c634a48a5b3f7ee94f2fe892197ecf273e41fdb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:16:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:16:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:16:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:16:09 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:16:09 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:16:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:16:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:26 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:26 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d74228be38b72434bf32e2c401515eae74ea0f2a83ffc834db30387e69a6916`  
		Last Modified: Mon, 30 Nov 2026 20:16:50 GMT  
		Size: 93.6 MB (93649609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8785bc2d1e8e41e96c3e310c75737f9f73287b96471913c23f307f706b04c67b`  
		Last Modified: Mon, 30 Nov 2026 20:16:50 GMT  
		Size: 82.6 MB (82582645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:335333707689f9b9022b99cd75145f3956a902ff724d11cc5dc6d8b75c60e108`  
		Last Modified: Mon, 30 Nov 2026 20:16:46 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06711d76a4af8f5844c712914874790172b4c8983b1571f2c65fbb59d790ac77`  
		Last Modified: Mon, 30 Nov 2026 20:16:46 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2806ce017dfa8d2bfe5d2887155554c8441ecfc6554b925c9b86a944cbb8ad70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7455562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6811f4435109c7c0cc796b4820a88258773aac1407347c9df5834ec645ff467f`

```dockerfile
```

-	Layers:
	-	`sha256:d609c31703abc8029269c2f85fb641c68cce37d83ca682f97c2e255bf05f2515`  
		Last Modified: Mon, 30 Nov 2026 20:16:47 GMT  
		Size: 7.4 MB (7439661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23b07f5650bd1defe55e22976a121842fc5408ea7c153e8d18a587911f800f88`  
		Last Modified: Mon, 30 Nov 2026 20:16:46 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:451ebff267f06b6ccf2a365b3c08fac420aad5223b86136a60fa10ba9605429e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.8 MB (224846328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ccc674d9608e1acc19a80fde152365003c78cc01162c8fd099bbf048230fb75`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:22:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:22:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:22:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:22:08 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:22:08 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:22:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:22:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:22:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:22:30 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:22:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aadc36f2eeeadb3f8a0f0c499e4d8c41daaaa158e4463b3f83131f2c60db925`  
		Last Modified: Mon, 30 Nov 2026 20:22:53 GMT  
		Size: 92.7 MB (92662935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eadb62ac49ed7bcfe8cdef47e5d433d9518f945ac66c40b52ac57066ebd441a`  
		Last Modified: Mon, 30 Nov 2026 20:22:53 GMT  
		Size: 82.4 MB (82411768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68666d704d676a309e88e91082961482549f40aee4ad62328d81d6795cccb4f4`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f013372bf3e23e86cc2462b7bd21afd6ff18a0c1771a24846506d4bb301e2ad`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8531855c5b1f371b0f13dc0bce8ac06aabea1da0c45f8503c6f815fb9e080604
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7462070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2376634107845278156132befc7609815792f46bb6dba6893e0f52b9ef7d39c7`

```dockerfile
```

-	Layers:
	-	`sha256:99db9be4cac3fbec2b56b26f93f339d32d9258bbf2ea3976cabfe8040290bc61`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 7.4 MB (7446051 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e50f951aae8d2397dc425db8ab8e2191b4202cc86d5d1ab4a457b9f82503e83a`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:24fccb654e879588316a0dbd73eb3dd20cf24eb29f4bffdf932b2892079f3ea3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.2 MB (233168396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74a94acbdd2d3dd007a496582ccd6efd9e88263835a37fffb94a2bf8b0f4098c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 13:13:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 13:13:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 13:13:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 13:13:04 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Tue, 24 Nov 2026 13:13:05 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 13:21:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Tue, 24 Nov 2026 13:21:04 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Tue, 24 Nov 2026 13:21:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 13:21:05 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 13:21:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77460f63ffbbd60e78ebf62aee6406d52151994424c0d5fca464d8ef76632862`  
		Last Modified: Tue, 24 Nov 2026 13:17:56 GMT  
		Size: 91.9 MB (91933318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d636bacad17bb03083195e542d075d5555ae4ca620d682237fe2199b12277c8a`  
		Last Modified: Tue, 24 Nov 2026 13:21:51 GMT  
		Size: 88.0 MB (88003699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0ed39e1e0fc18a19742405d24189a2d2b6f13d7a7972b8eb9f2aa4cce2e7887`  
		Last Modified: Tue, 24 Nov 2026 13:21:49 GMT  
		Size: 608.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a3f8dfe4e89cc25c09b6dffdc570687f55c5134e31c9d92f3e4410db657905d`  
		Last Modified: Tue, 24 Nov 2026 13:21:49 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:d7a2debc43695d7ca11e8fd611f69d5d1db43441fbaa15e36e702d1a749c2761
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7442100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ae59791eac557100be70ab295dca4dec4d5088d536b9e28962efe853063718a`

```dockerfile
```

-	Layers:
	-	`sha256:4b02dbbcd83879202bbe511998980f65d9ca391856842cc7958d198be474703e`  
		Last Modified: Tue, 24 Nov 2026 13:21:49 GMT  
		Size: 7.4 MB (7426151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d439fd44ee7d57318e33b958472a5e62c4921a5fc20ea44fa32e07b9f13c925`  
		Last Modified: Tue, 24 Nov 2026 13:21:49 GMT  
		Size: 15.9 KB (15949 bytes)  
		MIME: application/vnd.in-toto+json
