## `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:797f706b995d181a0657a3b77dd40130ae97bf9d649d1692300322963500f7bd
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
$ docker pull clojure@sha256:79ee92975e8595ff0928bf497aa3dee564400138d07674a55c34509159c45059
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219145780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9364e55c1d71a6a4dcf37e1530ed1e06724355a2b73494c571032b5ecb6b5fac`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:32 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:32 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:47 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:48 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e85aa6bad8b95a30914a7e504ff58e572a075f345f5f26360dcd796e9d67bbe`  
		Last Modified: Mon, 07 Dec 2026 21:31:11 GMT  
		Size: 92.6 MB (92613932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95ca379b34869e59d3ca0483c9baa91494f4d0ff711ce6b6796f687ee6aa3188`  
		Last Modified: Mon, 07 Dec 2026 21:31:10 GMT  
		Size: 78.0 MB (78003928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:121974a013a1912e1cb90adf1726553a36304bdc448579fd99af9f93bb4611d4`  
		Last Modified: Mon, 07 Dec 2026 21:31:07 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1eaa70a5cb2a18e0fc30f63773df73a8d7947cd2ae5ad8a823be4a8cf05b455`  
		Last Modified: Mon, 07 Dec 2026 21:31:07 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:48c3bc61a9b9cd9a3d9af14f55dc4f97377a0e0941206473185cdc951edd47b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7365982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6e183ee913023b464b87a32260582eb9b2fcc4a76168f4ce35cfb97c1d56654`

```dockerfile
```

-	Layers:
	-	`sha256:80ed029148688f3807b6005d7171c7e28f0e8415852935f4e3fe9c4cff129b4a`  
		Last Modified: Mon, 07 Dec 2026 21:31:07 GMT  
		Size: 7.3 MB (7348057 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c85c20e6e77dc20ab6fbb182bf3c20a1526f4828a96189b3b55fbb1b3c04bf88`  
		Last Modified: Mon, 07 Dec 2026 21:31:06 GMT  
		Size: 17.9 KB (17925 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:bd242c263db31d895e3517a881736231ea187aa05827f23371307708062feb32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.0 MB (217952357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15b1b9e62178397c4e561537eaa5d2b31565beb8f6b0ccb9efc02ae476739aa6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:15 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:15 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:15 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:29 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:29 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:29 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:29 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a50b0da60cfb32a0fe5869afcf8857361dca15f77bffc18b58aca0b80da91b`  
		Last Modified: Mon, 07 Dec 2026 21:30:50 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:396fa5a30352641fe5c3792537ec801ded5e4737b2b0918b3ade06601ad1b30f`  
		Last Modified: Mon, 07 Dec 2026 21:30:50 GMT  
		Size: 78.0 MB (77984660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f9ff3d1740f85e00fa1ff19f58d9ea1855958bea2a6717e62c8bd6fbf85800d`  
		Last Modified: Mon, 07 Dec 2026 21:30:47 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f223553c0764ad3170b609b7033189e40dc9e72e8671bd146448ea13b9be8d11`  
		Last Modified: Mon, 07 Dec 2026 21:30:47 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a1fd0f159c5f49095cba30ab15227e08f9bf004b5a0d83c3752b0c7eda8033d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7372003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85cd081616daa02b4684bc9d9d8224c75575b285e3068fb139d7da90c4f15c85`

```dockerfile
```

-	Layers:
	-	`sha256:d30cbcbfc1e897f702d369087249faead90dcbc33377de4dc11da5914d78792d`  
		Last Modified: Mon, 07 Dec 2026 21:30:48 GMT  
		Size: 7.4 MB (7353889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:55da23503218424aa719465687f1f717d874a8a089bd8372eb65bc39d2b74897`  
		Last Modified: Mon, 07 Dec 2026 21:30:47 GMT  
		Size: 18.1 KB (18114 bytes)  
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
