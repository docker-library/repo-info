## `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:ec1c13a921dcc6fc66b79b508ef5efd4a783490792592f91bc44d33d74ce8eb6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:ad2b9626e432d9430058b9bef8e5e07ff9a12d2ae5aa3e75f5f60547295db582
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219145794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:259e0f212a6e2d5f214ed0c7d5ffc29683fcdb1be170d86c461228542ecc87c7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:43 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:34:43 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:59 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:59 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:59 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e368792c6d9e50c1b0999f93a01602d9bd24178e795aac47e739d40fd3538bab`  
		Last Modified: Wed, 02 Dec 2026 06:35:21 GMT  
		Size: 92.6 MB (92613935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3154ed8b5416e509e3786b3721313598b04eda21e3a253b5eec199caf4d93a5f`  
		Last Modified: Wed, 02 Dec 2026 06:35:20 GMT  
		Size: 78.0 MB (78003943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:588ad9a3b9e1af37064bf21c7fdcb10609eb4c431e1c67484009ad900706b5da`  
		Last Modified: Wed, 02 Dec 2026 06:35:18 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66ac9ce1db96610faba7478fc3c9b0920f9b4366a5eb9164f6294ad8ecb6f71d`  
		Last Modified: Wed, 02 Dec 2026 06:35:17 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:074d3e7bee234f9f2d16b56c8cdea0aa019320a1282edf4a7be672d1026d2cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7365982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:839cc868a3c8ca31968f9762634471d18a5da70ecd5772dd378231e1fc82de58`

```dockerfile
```

-	Layers:
	-	`sha256:894ed9afb784d7d26397560b9bc01415ca56352acbcc1382db2a2a0b66ed8704`  
		Last Modified: Wed, 02 Dec 2026 06:35:18 GMT  
		Size: 7.3 MB (7348057 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:74e8d26694dafd5045a76dce9eb7026efbfa69e8668ca5cbedefdde40a544685`  
		Last Modified: Wed, 02 Dec 2026 06:35:17 GMT  
		Size: 17.9 KB (17925 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c456aa6558094f09e067ffab6962fdd7352c335fd01cc5b96355800f8db07496
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.0 MB (217954207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb3b89a9b7e1d07652bb0e0e4b22b2587f0b263236c3369aca199da58160b04b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:27 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:35:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:35:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:36 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69affa42c6b4743eaa5c1d032a0fe475ba6f99f585c37c6c86d521658fa40043`  
		Last Modified: Wed, 02 Dec 2026 06:32:15 GMT  
		Size: 91.6 MB (91553968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9728a196caf599467614c9e01793f0ad798b36b5d15052b8350fa207f7ec2ec`  
		Last Modified: Wed, 02 Dec 2026 06:35:57 GMT  
		Size: 78.0 MB (77986439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ca6442c5389b58f73a832c7a3a38337cf3a3d9b93273ce24b42d8678b6c5b35`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1c52faac06894100ab16daef7946d26f02a3ecd0f95f241fd95e8c1480229f6`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:4028fbdee6eeed81238c842220d00fa16851f38324aee78e1380af5528dc60bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7371051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99c2790b52d173a0602a205ca46233813306396ae5367ef8016cd9ecceb74668`

```dockerfile
```

-	Layers:
	-	`sha256:5c14667bec85655eb0caea8c3b3af924e0671a9ac070189e345e42d3bb5870ac`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 7.4 MB (7353889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a3f979f47542b20d0db6f911c132e04925fa1e1f89ee31a08e69768081f5fa1`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 17.2 KB (17162 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:5ffc86c2d17b0829413259963561febe0e5446dd25bcc9de69de56533286b12d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.3 MB (226313728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7e75bd144f2b649b8d721dbb668ec6f581c50a4a7c0e860522ec7deebb30d93`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 12:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 12:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 12:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 12:17:51 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Tue, 24 Nov 2026 12:17:52 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 13:03:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Tue, 24 Nov 2026 13:03:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Tue, 24 Nov 2026 13:03:42 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 13:03:42 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 13:03:42 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a404324abe79bce4b7b38d202f674065fc61b05b33219ef7a7652a1aff6ae4c1`  
		Last Modified: Tue, 24 Nov 2026 12:22:14 GMT  
		Size: 90.1 MB (90119602 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa74d9b84444836aa13850ebc2c879dde90991486b46ebe4d02ddadf192ab4b`  
		Last Modified: Tue, 24 Nov 2026 13:04:32 GMT  
		Size: 83.8 MB (83824081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:665b1f0f1173d99cf8bfdf260075f5521d1fece3cfddcdbee3a6999260816cd6`  
		Last Modified: Tue, 24 Nov 2026 13:04:30 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f94b54c1cf72fae788e6c4f45cd63a50faed56ba84cbfab5e826fda48c6866e`  
		Last Modified: Tue, 24 Nov 2026 13:04:30 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:2dc18eac15b8f4810bd8530261a6ed33d7b16d2f975af8741b2dc8478aa5bb5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7352747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79de805e9a354b7bb8bed526012e63f2f96a2433db86f276d60e904035b6a2a3`

```dockerfile
```

-	Layers:
	-	`sha256:34b6e98e4a857d64aeccbedbcc841889a3c2e7cb637a8c81a6baa33b035d6e8a`  
		Last Modified: Tue, 24 Nov 2026 13:04:30 GMT  
		Size: 7.3 MB (7334738 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bfdb1581c5ad166163c50f0184a41e2c37da230a1302032b53b1378d8e7031a`  
		Last Modified: Tue, 24 Nov 2026 13:04:30 GMT  
		Size: 18.0 KB (18009 bytes)  
		MIME: application/vnd.in-toto+json
