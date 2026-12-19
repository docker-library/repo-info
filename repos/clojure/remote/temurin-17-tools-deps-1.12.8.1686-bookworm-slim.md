## `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:05f5ebbee999cbc9c9a738e6aa3ef0c7a97c5c7f9240788886a19d6ccc030439
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:b5d9b83d2d82594b0054bb446026e6e376dbb0e0c4ff528c353a0dd28c751104
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 MB (240879953 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e3b681d9f89baf8f64cda6c2296d8c9129f7a669467c4e953a09e78588551ed`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:14:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:14:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:14:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:14:49 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:14:49 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:15:03 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:15:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:15:03 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:15:03 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:15:03 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d17e26952d0cfe1d7f48abe67e158666179e703564e2b68117db36799ca4c07`  
		Last Modified: Sat, 19 Dec 2026 03:16:05 GMT  
		Size: 146.1 MB (146114246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21b34b22f91d5663ebe45e44da3d4bd72da9dfb22c52b09be9ce2603ee997ae`  
		Last Modified: Sat, 19 Dec 2026 03:16:03 GMT  
		Size: 66.5 MB (66510386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94ff087bf8c08fc0536569e020fbfdeeb9dc735f8d694da7367ecdf91123b47d`  
		Last Modified: Sat, 19 Dec 2026 03:16:00 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c49c907cae174f4a2ac854aa01fd0725afe2efab206a3b94035807a4547dff7c`  
		Last Modified: Sat, 19 Dec 2026 03:16:00 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ecb06136e0ba2216683b8ad9c400104a324e6ce896ecc1d99934d3605c8fe29e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5177084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:600bdfa62f44bfd1b62dd218644263edb37a904e1d4682986e30b3f53ac2552a`

```dockerfile
```

-	Layers:
	-	`sha256:25224645a173be55ad70b39af4e42ed3768fddc8825bb0475f3b4c3ce05ca92e`  
		Last Modified: Sat, 19 Dec 2026 03:16:00 GMT  
		Size: 5.2 MB (5161094 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:666312d60095d6dffc105b74e63064985741eea353f8ed5e458f654ee7048167`  
		Last Modified: Sat, 19 Dec 2026 03:16:00 GMT  
		Size: 16.0 KB (15990 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:22766f93da86c5d5c888fcada17fb51d97695514c6a70cd1b9db4d4fd7b41581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.6 MB (239646228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52f86b84f9434f2ebf621ac3597e43cc1594c2a27de1016f811a03b34ca9fd12`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:23:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:23:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:23:38 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:23:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:23:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:23:38 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:23:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea282a728fd36bc2c5fabf6d7bbc289ea6386f6e7c07a476e09d2faeca2c72ca`  
		Last Modified: Sat, 19 Dec 2026 03:24:33 GMT  
		Size: 145.0 MB (144994588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:350268c934b9000fb69cffc45b0a1520ea0d61297fc0a5af3af551ce3fa9424a`  
		Last Modified: Sat, 19 Dec 2026 03:24:31 GMT  
		Size: 66.5 MB (66495984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea429b15f28d7c6cafac5636717a9030aa68b966cb4122c16bcfdddbd5d13ed`  
		Last Modified: Sat, 19 Dec 2026 03:24:28 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc6dd2035aa0b9affa53863dc20951e2c899bd359abb111a0c3271353817a48c`  
		Last Modified: Sat, 19 Dec 2026 03:24:28 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:38c26c748db565c2a5f5a9866fdf391d62406d6562ddd1e2ca6edbe4b2aa065b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5182963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8800bee706ad535f578f2c9a966f279d1e8750dbc827489ef2f0a9e63c94244`

```dockerfile
```

-	Layers:
	-	`sha256:074157c5075d2f91f35603f05d9ae040f03eee916c923bb1a3623639a2b1bc40`  
		Last Modified: Sat, 19 Dec 2026 03:24:28 GMT  
		Size: 5.2 MB (5166855 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:74511e3e171febdbdbd749d2e716e80f30ef5f0b5801e2655daf477508d5224e`  
		Last Modified: Sat, 19 Dec 2026 03:24:28 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:f110dec0f7832ba078eff6c83a6d14c0a56effdd34cfe477de81ca40061a74c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.3 MB (249316157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:504137ba669fc6e885bbda24801a18cb94af54645cb900dbf7e0254eeccfb7b2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:19:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:19:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:19:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:19:33 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:19:33 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:28:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:28:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:28:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:28:26 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:28:26 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c5d1c15ca36b03adc391f90824bd22bc34448f367945a23c0ab256bdff194e2`  
		Last Modified: Sat, 19 Dec 2026 10:23:13 GMT  
		Size: 144.9 MB (144893028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06af0481c175cbd46ef5287250518d3ca1fce5de378817c9ba2e49120456a02f`  
		Last Modified: Sat, 19 Dec 2026 10:29:36 GMT  
		Size: 72.3 MB (72334204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52a1b2bee7f2d4edb9a16ac5c7d525e735951effc98acd7a17776079ec58981c`  
		Last Modified: Sat, 19 Dec 2026 10:29:34 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84af43e6589826bad21bf37784313ebc943215a705ca1264634931f479eda40b`  
		Last Modified: Sat, 19 Dec 2026 10:29:34 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6ac5f216015c5dc05226739016e5d24bf7b89416c13990423e7ad17d7d1dbd0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5181336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8179a7279f83dbdd341207af0a9cb0f6a18f76ba7f2d2edaa08cf5ee25130e2`

```dockerfile
```

-	Layers:
	-	`sha256:54f1d40fa1ada30fc7bd20b30c9b2f8389bb937b851372d17f544ac134bcfa2b`  
		Last Modified: Sat, 19 Dec 2026 10:29:34 GMT  
		Size: 5.2 MB (5165298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:444bde9b2ee8afa2b4815f78ae949b8037f908b41a9610bc4d96221063b91b7e`  
		Last Modified: Sat, 19 Dec 2026 10:29:34 GMT  
		Size: 16.0 KB (16038 bytes)  
		MIME: application/vnd.in-toto+json
