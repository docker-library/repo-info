## `clojure:temurin-27-tools-deps-1.12.8.1691-trixie`

```console
$ docker pull clojure@sha256:0af185fcf5e08afaa15f8f813a56ac1621a794215727bb1d549a0ee423b5375d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:3c673efe21de3bc48fd21d6c279ea296184d0c54597eab9c1e6ae23023e88559
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.3 MB (226321813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49b8641dda42096c3165a52986289e553aecaa072641b50b89cf63e21c11edbf`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:15:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:15:29 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:15:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:29 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:15:29 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:15:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:15:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:15:46 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:15:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e2cc1df189308e6f904c2e16ab1015fed4eed509860afe0f7d5b551d15264d1`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 93.6 MB (93649646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1872bc963681d323f0ebb62b9b6d6d4a2f0dbd945264140c4781865d2fff123`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 83.2 MB (83166634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b7ceb02ce87f0c262981535b26a698b9b06cdd1c8ba0f214d30c3a405424f9c`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c602ce1dba4d6e3de3795d4f60cf052d9f0d82dfc029858f29135304d020ac76`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:fd49cc5c58d317539075ddbdae38505e2f81f6ef8be929faa871c7f9ec855c67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7497080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db8663f9fd7c9941df9c4e0dfa6ef8046e1e09b0169219936cac48db1792fef0`

```dockerfile
```

-	Layers:
	-	`sha256:8d3dbbc91e25286c191bf127b1e57916054aba8c019175837d1af9d1752da268`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 7.5 MB (7481179 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aade181035296c0001feefc4622029a72362a4b7dd0869e762576b9c195b2d00`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:00a3cef2c2b3f4b0cce7f53ff112e4118ea3fd8947e0c3b51793e22d20151b83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.5 MB (225531797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81ff7fd4364d4e2e416fa712948344efa5fdcec1896208259b775e442e846c9e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:22:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:22:13 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:22:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:22:13 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:22:14 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:22:32 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:22:32 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:22:32 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:22:32 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:22:32 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab68c9d17cf0e6f82f89f987a9d838b44044e12f53ba008e296419cf37fd890`  
		Last Modified: Sat, 26 Dec 2026 23:23:20 GMT  
		Size: 92.7 MB (92662949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe29d38410d560a22eba50fd0c1200de85147af89decb8b3fb5b6677a5aefaff`  
		Last Modified: Sat, 26 Dec 2026 23:23:20 GMT  
		Size: 83.0 MB (82999244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9eddc6ae899deb1d85bcc169dc3ea405ff603d2e2960b7658361d5e34c4b660a`  
		Last Modified: Sat, 26 Dec 2026 23:23:17 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d114d1c94926a02ace6a9a1fbe5c59f71a7cd809e99807837e98f03b242d43ac`  
		Last Modified: Sat, 26 Dec 2026 23:23:17 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:0aba54e856960142d8fbada4b4b167c805f53194a69d08c0534ee71bf9d1362f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7503616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cace256bc41931edbd1c727c881b305dc1a1e4e710af16f5b38e65999f1f9a43`

```dockerfile
```

-	Layers:
	-	`sha256:59b67e3d2aeca89536f3c7877b7c758e53958dd03dd2ffb5578cc093cf5f28bd`  
		Last Modified: Sat, 26 Dec 2026 23:23:17 GMT  
		Size: 7.5 MB (7487597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1917c7a729092e0db0f6d7e8f3ba139920dc8ce71c31d895134dc0d584471c04`  
		Last Modified: Sat, 26 Dec 2026 23:23:17 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:b935799a9eb90507a2ee45b631e6fe81db34ed1bba6d00b8965686b689aef18c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.8 MB (233827342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2c43fb32c21b29074dbce847e6a2095a67d93b9b8e187e8a27eb3ef6095cb25`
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
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 11:03:10 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:21:33 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:21:33 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:21:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:21:34 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:21:34 GMT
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
	-	`sha256:5845b1bb0ff7a08617177fd8083b39c2f9d46e35e4e60e4fcc6485e895f811fd`  
		Last Modified: Sun, 27 Dec 2026 00:23:20 GMT  
		Size: 88.6 MB (88579473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cddb5b5d3fcbf97cf552e199de8bc48514b9f6e84014e65320d4d5d1917d1d9`  
		Last Modified: Sun, 27 Dec 2026 00:23:18 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98205cdf021a100f693b14a3540caa95316f6a1f99bebf7817760e12a5be6815`  
		Last Modified: Sun, 27 Dec 2026 00:23:18 GMT  
		Size: 900.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:b4743ea4ebf3afbfb0db43acbca1afa5287b83cb3154a17bc89a548c950d221a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7483906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:421b75811cd2dabf8d55c510ede059d4bca59a91d10744d1ebcc1a64afccd89c`

```dockerfile
```

-	Layers:
	-	`sha256:9711f8d124d915278abb27dd4db57f09232f0c85149681bc3df163f55a0b8c79`  
		Last Modified: Sun, 27 Dec 2026 00:23:18 GMT  
		Size: 7.5 MB (7467957 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6658e868c790bcd2556a003985e7561045faa455d5e8315f797fde8f8787e8af`  
		Last Modified: Sun, 27 Dec 2026 00:23:18 GMT  
		Size: 15.9 KB (15949 bytes)  
		MIME: application/vnd.in-toto+json
