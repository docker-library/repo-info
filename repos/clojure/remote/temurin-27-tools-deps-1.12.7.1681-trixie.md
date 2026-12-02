## `clojure:temurin-27-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:27a790c5646c5315a07a3fe87bfc8e4dd39beb6d221a9a46e57eb1968031000f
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
$ docker pull clojure@sha256:6fa638c56ef81282da5c46966790c261ff0f7b308a4ddc7065bd65cd72a46296
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.6 MB (225643866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9862971243a3d534042da16302fc7006b31a77bd796b3bf04eb096b2766075b2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:36:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:26 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:36:26 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:41 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56f9794033420609278679d6f705d1c2d6ce039681de27cf3038ebb7d9760f6`  
		Last Modified: Wed, 02 Dec 2026 06:37:03 GMT  
		Size: 93.6 MB (93649645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bdec79048bde806c82eae251d673323241fc0e7bdb2950ad8a53844e17dd837`  
		Last Modified: Wed, 02 Dec 2026 06:37:03 GMT  
		Size: 82.6 MB (82583394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7021c80b8415a5bb2f42305e9f17523bb18a1b70160638577e4b4d1f50d961c8`  
		Last Modified: Wed, 02 Dec 2026 06:36:59 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc349cd787de1e03abab30f0d2cac3466830240ddd624944572869a25e0d9511`  
		Last Modified: Wed, 02 Dec 2026 06:36:59 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:654642ebff3bb4e51bebcf167b4457b96028d67b0fa994ad0a173c2e862b4061
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7455562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53f101051a7d6d204c029f34b8f1068dde5c26c7b3f1075cbe1d98e6d38f62a1`

```dockerfile
```

-	Layers:
	-	`sha256:f771f2ea65385265af65e0761e3e8baee83eadcfc694728982226a31ae34b43b`  
		Last Modified: Wed, 02 Dec 2026 06:37:00 GMT  
		Size: 7.4 MB (7439661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7fa866fed869d9f0b150b4ed2f3ca2aefe1266af76e223c169580a4b07f1dbf8`  
		Last Modified: Wed, 02 Dec 2026 06:36:59 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c992bfe317bcc6603eb553a20824a93bb148658e99d612598aff481b5bac09f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.8 MB (224846284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f59c8ff88017f08a4753a0ded62249e9724acb90e6f48907df080177695dd5fc`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:37:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:37:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:37:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:37:02 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:37:02 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:20 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:37:20 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:37:20 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:20 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:20 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a786b3fae260d394ff577f13a836566270f914604304f525647aa7e7dc41274`  
		Last Modified: Wed, 02 Dec 2026 06:37:46 GMT  
		Size: 92.7 MB (92662993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f57774529665414831c74f611c655c970e2466289d28de807d69df47e0a0d7f`  
		Last Modified: Wed, 02 Dec 2026 06:37:45 GMT  
		Size: 82.4 MB (82411666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca961810d4a0d5d5661c994df84bd332a65b83c3ba82aeece86268f01ab66d42`  
		Last Modified: Wed, 02 Dec 2026 06:37:43 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66e0c27c3c7aeec89d4be67f37a2b3510a34f7d13380ae524b908d1714d4d52a`  
		Last Modified: Wed, 02 Dec 2026 06:37:43 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:6367554eb04393b52f0c6f97d6c93894092438d2f32c305aa951d9328c007ff0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7462070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18c76e343f7bb4eb69844c35522b37244ba90af651e99a6d67e398899672dee0`

```dockerfile
```

-	Layers:
	-	`sha256:0ff5f25f3fdad3bd146e4dae41cc5c99db6996ebd143a286df5ad2a3e0545005`  
		Last Modified: Wed, 02 Dec 2026 06:37:43 GMT  
		Size: 7.4 MB (7446051 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c19b5184ab253c01c119a818f91f90e1f507079098ac1df229c5ea0d66152bd`  
		Last Modified: Wed, 02 Dec 2026 06:37:42 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:0338eb6abf85023ef732747257226b27ce60cffe1c2a2580f0e9553ef87c1fc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.2 MB (233168687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:274426c8b92bfff974ecedadf96eb304ec9959d90bf6d9965848102e764000cf`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:44:01 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:44:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:44:02 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:44:02 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:44:02 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4617c3c7f1f1d61ba9ba53efae51debbace4b78582397fca51a2d056a4835c8`  
		Last Modified: Mon, 30 Nov 2026 23:44:42 GMT  
		Size: 88.0 MB (88003984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdda06e61342d298bd3925a82572f692f945298aae3fe55bd35d325804bd2a8b`  
		Last Modified: Mon, 30 Nov 2026 23:44:40 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f44759b5208e6d4d4196ce22db8a09694b8d55dde50532459c98a0a660e2bc0`  
		Last Modified: Mon, 30 Nov 2026 23:44:40 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ed7a31ca5e0657d5ca3fc9a1d72d70c99f4437ff74fe7700411b8113ca7a8ee1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7442100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:135ca133dcb4250cc43cdb005c23b644d30ba888903e56e00ef769c4814b795d`

```dockerfile
```

-	Layers:
	-	`sha256:372323eb2563ced785346c1c48e762998f31d7d46f482aaa2c70366c23720413`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 7.4 MB (7426151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65a18ac4fb77e18015ec9b50c3f1a3b296cf9995d42cc088f6f7a3de1477ad7e`  
		Last Modified: Wed, 02 Dec 2026 08:38:27 GMT  
		Size: 15.9 KB (15949 bytes)  
		MIME: application/vnd.in-toto+json
