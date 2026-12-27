## `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim`

```console
$ docker pull clojure@sha256:ce7aad068221c1104f770b224d28497be4d6a2fffac12465f896d953729e1c00
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:03e744096ace9a44fb64021f2f028eb34af80a7966c9b0ef4d43db2e52442cde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.8 MB (253766187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad322e0b58054dfe006982d4b469b0cf05d0fda4ef4f30c395c01ed0fa153d62`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:13:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:13:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:13:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:13:01 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:13:01 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:13:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:13:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:13:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:13:15 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:13:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cec4c6ba3ea9893cf3c81de8de304297ec604ec49df6d9e369ea2ba575f9577`  
		Last Modified: Sat, 26 Dec 2026 23:14:03 GMT  
		Size: 158.4 MB (158440962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4be3c9036a997ecd3b494dbd5d220fc6b799a76b7fc89df85dae4b080ae3dd34`  
		Last Modified: Sat, 26 Dec 2026 23:14:01 GMT  
		Size: 67.1 MB (67069897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:549abd5bf90b5beebb005706f0d038e0c34bed887024ad14d01e40b20baed06b`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40d7db7713fabd913b3a0c66f3d54212417752545b9bcfc2c8dc0c654fbd2c9b`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:093f627e0baaa1593a228bbc51466f363033b2087f7231dabc04f32f92cc8a80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5177089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fff29d0127c92dde57d39f2c16ba685fde2cde87e4fc5127834d13745aca3a2`

```dockerfile
```

-	Layers:
	-	`sha256:7ce07ee134e8e8031ec305f3b4a6a4ece2a157f63d5bb15176c2e70768bbeeb0`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 5.2 MB (5161099 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d87ee6a71cc38a1313a6a98fcd9c3d7dcc86d9253d07e1e5f577d464915428e4`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 16.0 KB (15990 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:630900b8b913e1ac7f7613c7ab7ca924d6867733889cf00d895f03e881feeb31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.9 MB (251947391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47afb5cbf44e4efd5633221f8e38f7f056ec7230a0ef860aea631786531c185c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:19:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:19:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:19:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:19:22 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:19:22 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:19:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:19:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:19:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:19:36 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:19:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0ebc974e3cf81a3fa830dd294e8184c31fe008efcd6988fd5d7b18d1aa92786`  
		Last Modified: Sat, 26 Dec 2026 23:20:29 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c28eded33cf7d6286e41edc4ca97a5b555e0b3b9e2c82056fd6c6799c2e992a`  
		Last Modified: Sat, 26 Dec 2026 23:20:28 GMT  
		Size: 67.1 MB (67071109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9da64a50aefd431d83a764ff1c9be857d8b367881257384ad95cceed8a849cc`  
		Last Modified: Sat, 26 Dec 2026 23:20:25 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c18eb26e39398968bf1b29fb94458129b213c19e96599e5c6f183a21385b76`  
		Last Modified: Sat, 26 Dec 2026 23:20:25 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:81f8fd68713a722dc98fbbb3664cc62dc8b39228d78f66384bb9b5f6e03839cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5182968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51528a00acd0a3555bfb4f029b63488a6bd04d71b8a8f79de2d244527588dd93`

```dockerfile
```

-	Layers:
	-	`sha256:90bd67059f3763dd0de6991c84ecb11305e99fc354559e36132341bd4372dcb8`  
		Last Modified: Sat, 26 Dec 2026 23:20:25 GMT  
		Size: 5.2 MB (5166860 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c58fde5c2272ffeb801d98a0112c289d8b883876f213dd85064bccd4a3baa6f7`  
		Last Modified: Sat, 26 Dec 2026 23:20:25 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:46f5eaa6a6618faeed474b207c86d21bf7b4137e81a27a026ec677414775d688
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.6 MB (262602038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a9f18d5eedcc79a95f2dd476742e5d2a5dd3bf57c82270549a668620b25cc28`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:32:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:32:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:32:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:32:28 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:32:28 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:04:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:04:51 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:04:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:04:52 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:04:52 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d12f6a282e35ce1ffaa1b126344df1dd1baf5c412f66f6162de71704fe018db0`  
		Last Modified: Sat, 19 Dec 2026 10:36:06 GMT  
		Size: 157.6 MB (157596441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25784060a17f1d742a7d7cc34a616de9760b77f51bfef06ffb8d9d7d71453250`  
		Last Modified: Sun, 27 Dec 2026 00:06:39 GMT  
		Size: 72.9 MB (72916665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bd9b0614ac4f11ea402b050e5c0fefc3baf2d0902cd1e3577ac11be7a3d27ee`  
		Last Modified: Sun, 27 Dec 2026 00:06:37 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e75c39431ba373f034a682b9e36be5224ef706e13f79089f2bfffbefa8e737a`  
		Last Modified: Sun, 27 Dec 2026 00:06:38 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4ba913b1fc4ee6e2e0200c6d17ad66132686a969dad07745b77c8b13559846a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5180386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a93a9b97f84cc40e9db09673fb9549cfec29defbf89589d99f63573890d70e92`

```dockerfile
```

-	Layers:
	-	`sha256:49de35da74b1b4489ea456fdc99903ebdc8d9d7b3adf9337f3be12c99a9b1a44`  
		Last Modified: Sun, 27 Dec 2026 00:06:38 GMT  
		Size: 5.2 MB (5165303 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:094279ff3a1462f5e5c56397b2450fc469c04f8daa77b8aa98d6f6248a19112b`  
		Last Modified: Sun, 27 Dec 2026 00:06:37 GMT  
		Size: 15.1 KB (15083 bytes)  
		MIME: application/vnd.in-toto+json
