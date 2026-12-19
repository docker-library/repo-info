## `clojure:temurin-27-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:c9a529f63927eee429759b544c33482ab8882afd4aa6f595202191143e305334
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:560af9cba381e02875c82508d124ae2cf8d563b1f62487704afaf636f24c2248
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.8 MB (225750528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7d6e22ab8fd07cbf7f6abecbcf6efd16979b77943f8e3b60ddc2446a666104d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:19 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:19:19 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:19:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:19:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:36 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f46e4fbba289168309644b923badb6116938b06c03c6f2eddf92582d9d99add`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 93.6 MB (93649683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d713e75c6a27e86f8102c8acfd3110b7de96c891fd97a107bd38f7174b920af`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 82.6 MB (82595312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53700cbae54bb9f3b5df17234c580fd8dfd34ceceba3dc6485244c6038be1477`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f36e0528f82b40724f09d5f39999e09d6282ade82b55eb3d10c32f430378122`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:5ed29c2ff95b00788b43c22aa9aabaaa8fdb6acc638f2ed73621adfe1527c5f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7498927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fe0296ef90b8dfadd79b4672db69867935df1b1d2f70b74c043c999facab62e`

```dockerfile
```

-	Layers:
	-	`sha256:a7f1068ba45f64789892a9dbdad69eb38b981dcf0d1215bb9fdc4ce2510e145a`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 7.5 MB (7483026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca50443029a0c530064295725c57486ac49609c42e9c83882dc5d4558596bb08`  
		Last Modified: Sat, 19 Dec 2026 03:20:25 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:cf3132f5dc489370eae1e6a44bbe506950855cdc054243dc0e103f585a2e38f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.9 MB (224947240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4f5aa32916929938fddbb1fd35ba76ddc7f148c56e5d3adbe916b2674cb0cee`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:28:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:28:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:28:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:28:48 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:28:48 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:29:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:29:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:29:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:29:08 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:29:08 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27f408480f651f1a58ab3a9e065009bd3bd671fd81c16f13074d366febf12cac`  
		Last Modified: Sat, 19 Dec 2026 03:30:05 GMT  
		Size: 92.7 MB (92662995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1adf48a45b49df9b9ff9c1dd2eb175991064a146bb3fad5211def502b3b5c4a`  
		Last Modified: Sat, 19 Dec 2026 03:30:05 GMT  
		Size: 82.4 MB (82414636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef1a06ded5ec16bf593026fe4c480b2eb9667da6802bba415d41a845ed25e6a8`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdf675e1bccb9ffc8e6b7bc8be595cbd7878b38600ec3ec18f4395c19104e26d`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:98e502067f9afd3f885880a9c820503a5a706a2b98c17817ebbf5c61e80fe62a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7505463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbc342513c58b30f5c46f7d1456be53035cae533f1076fde648decf0be231beb`

```dockerfile
```

-	Layers:
	-	`sha256:96fb39c1f40e5cdd50bcacc7e0aecca0c7a5e03de8fad04d1e1d937f3b03d7eb`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 7.5 MB (7489444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ff04d83789e5d8cc6d84b0198f70505ea9692256ca9369392d596208b806397`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:f6cf8434ae17e03f33a14eea078ca04f7ffdb514a1597db3ef456b143659f928
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.3 MB (233269306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25e5cd333d1ac4c7d5088b8c1376d9c573067ef7199881f3f3503532635dae61`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 11:03:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 11:03:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 11:03:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 11:03:10 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 11:03:10 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 11:11:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 11:11:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 11:11:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 11:11:59 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 11:11:59 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d06859eabc362753792954fe8a9343b7357c790a01da55e81ea28cf81f367729`  
		Last Modified: Sat, 19 Dec 2026 11:07:58 GMT  
		Size: 91.9 MB (91933324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb39ab5ba654e29e654d524115ecefeef387c65d890123f8bfcb3cd3bf359ab6`  
		Last Modified: Sat, 19 Dec 2026 11:13:44 GMT  
		Size: 88.0 MB (88021444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c51123763659634412f687d3fa44781117d6eba730f2c5f1036444365cf8bf9`  
		Last Modified: Sat, 19 Dec 2026 11:13:42 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94dc6002267a37ad892a009b35c02c8fb41822fc7f5f237fbc1c04d524e80a87`  
		Last Modified: Sat, 19 Dec 2026 11:13:42 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:bea332422c1936d033e114904e09ce1c7da17845fd8f6b8c48c999eba3fa7726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7484800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d293184d44dbe82e59142acd91992eef05ae4eabd95719e6cc53fbc1e90944b1`

```dockerfile
```

-	Layers:
	-	`sha256:a5195170343a8927bade0e5b3943fab9976cae1414b8c6ab064a821a3a426019`  
		Last Modified: Sat, 19 Dec 2026 11:13:42 GMT  
		Size: 7.5 MB (7469804 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02c3ef26866634d3378e008ec7baf97704a99a6b2d4aba5c4ee0b670e37e5be`  
		Last Modified: Sat, 19 Dec 2026 11:13:42 GMT  
		Size: 15.0 KB (14996 bytes)  
		MIME: application/vnd.in-toto+json
