## `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:36640c1f2a2709cf1d5ef8cbac15c25a70f481f31b406b7c3e4ee664e2dd3384
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:e8ed9d90cbd2b14a5a03434b48a8436e6b1cba6a917c3904a2f5f405c85d2cac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.2 MB (219153492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0e06af0384ea9524fc5f1b201e83a3851741f0c82be80878664f487b22df164`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:17:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:44 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:17:44 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:17:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:17:58 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a6ad7d316011820be87153cc372f92641794225fd99cd08b6e092e441d6fc6`  
		Last Modified: Sat, 19 Dec 2026 03:18:51 GMT  
		Size: 92.6 MB (92613944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a902e5a42f251054e26747cbb5b2938814ac5bc7af313a7a18b5eeaacb503b2d`  
		Last Modified: Sat, 19 Dec 2026 03:18:50 GMT  
		Size: 78.0 MB (78004229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae1a1aa7038ad7a3c087414e569d1e951ab1eceda2e7ca1882da8de6c0ac9fe2`  
		Last Modified: Sat, 19 Dec 2026 03:18:47 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a5c2c3a4997905eafa66a82896ae322b2e2529e6e3353388d42d14c1f2c44d6`  
		Last Modified: Sat, 19 Dec 2026 03:18:47 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:28ebbf2c78ab67480edcf8cac6507f6234cfc079370105a453686bcd7e934f1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7408943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3874a543f72605f11cbc384c2ed48974cec8873d41e01985547c6ab5378cc99b`

```dockerfile
```

-	Layers:
	-	`sha256:78850298d379183ada483ec7aba7f495ceb5c92b3657f0d9b25e03bc86c3ac0c`  
		Last Modified: Sat, 19 Dec 2026 03:18:48 GMT  
		Size: 7.4 MB (7391018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:182fb007d0145690586853adcfb20ef3765cf5286834645ae36b8e0f4c1be663`  
		Last Modified: Sat, 19 Dec 2026 03:18:47 GMT  
		Size: 17.9 KB (17925 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a12625e70f2df88e7ca80dfaa72c52517497adcd78b667bbf160b5f95eda3e36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.0 MB (217971670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82225124f726537bf91f880ce5eb6cec0284796d1919ceaae5a91328981b4037`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:26:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:32 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:26:32 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:26:49 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:26:49 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:26:49 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:26:49 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:26:49 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62aa0c9811c4d4c1883da73d12ebb5a0e41f69a1fd68753f5a9cf54b58d673a4`  
		Last Modified: Sat, 19 Dec 2026 03:27:41 GMT  
		Size: 91.6 MB (91553897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e7b0291ff14271e30f3117364aeededa659a4019466cd3872ac01e1ba95dd3`  
		Last Modified: Sat, 19 Dec 2026 03:27:41 GMT  
		Size: 78.0 MB (77984894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d9b0a56f548f27bd0224f741b99fe6d99da46b3a50573d263a9fb40b1907c64`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4012dc792cd7e3be909e09b52abda5a3c43dcce0bf059c997e5fd930a9fb21b`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:9fab1636e3694dec1df6900ebd5cd024a05943c47d357fe4f82d41a8e278285d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7414965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:424cf1862157710b6b9dbb6dcd669b719592d2f6701be29d4f342c7889d9a62f`

```dockerfile
```

-	Layers:
	-	`sha256:ae8f9f307db2c8bf043261ae38433dcb2133c4992da3ee4fe3c89668a49171a5`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 7.4 MB (7396850 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0df0450a994351e6807d5c1052a019c12f9fc185f2b740e32be757789bc76cdf`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 18.1 KB (18115 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:f35160e85601d4192e6a84498ec98167311aaf369e337ad5385f1934c3d22fe6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.3 MB (226312781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acad864df4fa47183c3cd4c66f82a5cbb7fbc0911b168223ecd85785d65d494a`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:49:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:49:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:49:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:49:11 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:49:12 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:47:02 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:47:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:47:03 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:47:03 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:47:03 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65fcef186f05af6a12f8c69b1521e471b61d476d340b99e46277ee57ebb1bc5f`  
		Last Modified: Wed, 02 Dec 2026 07:53:15 GMT  
		Size: 90.1 MB (90119634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dcc23a98aedfce99f84698d4c9bcd878ce81a1183de5b355c96afdb3456cddf`  
		Last Modified: Mon, 07 Dec 2026 21:47:48 GMT  
		Size: 83.8 MB (83823101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad5b23f87aa56d25a00c0380f625a498a0a19a382146e423424af2f7b5a62a10`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1465a6664c5b717751b7fb35f6ec68f5c3e38438616b6c021e33a3188af62e6b`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:97ff7d95bfcf73ae45495088a1172f2193843b1742c31d19103799cde6716274
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7352765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0022485e878524abfc17b86d18988b95b922525a32f394c9f4dcb936849799e`

```dockerfile
```

-	Layers:
	-	`sha256:6945065247913b6992df737b5ed704f41b491c8430eb524345db420fddca950a`  
		Last Modified: Mon, 07 Dec 2026 21:47:46 GMT  
		Size: 7.3 MB (7334756 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63073b5c6b2f28be0844fc1ddbd0486cc9221607e55859fa3b271a0782db8404`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 18.0 KB (18009 bytes)  
		MIME: application/vnd.in-toto+json
