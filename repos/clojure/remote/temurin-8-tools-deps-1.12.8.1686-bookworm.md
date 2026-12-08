## `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:0cbd3af10c43605ca0b4e0aea6ebc8eb42f4f5b39f36b125fc9676c66c3dadc0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:a755d2a591dac9e77e0fb70f0d24657076fe3f73b18aceda9310f81311a43545
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.7 MB (181741446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36610cecc1a8aecf9ccf997104ae699af2781793d88638d47462c9b6de95a66b`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:30 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:30 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:43 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66edc232f48a9b8bfcdd60488e72d3bd83f7f18e77cb36a396bf77f8a6db0b12`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3975e3f1f9d8297e68e474f943434376c1c2e4125b98629ccf30462d04c96b6`  
		Last Modified: Mon, 07 Dec 2026 21:29:01 GMT  
		Size: 78.0 MB (78004171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68f2b6eae53c77741e8990d96a49ba3498d4a8cc3e871629740a22dd272ae99f`  
		Last Modified: Mon, 07 Dec 2026 21:28:58 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:458d6d3fc684858db8347df1f413f77a59e5b7f3a77ef1bee858ab6881e0152a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7513363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74daff0ae7eece8dcfdf5c802e3f4094d1064d804d80bc8a4215412f732c0f55`

```dockerfile
```

-	Layers:
	-	`sha256:80ac5b9f42d9d3c792aeaee7626c9ad8cefd2b77b8fea22a35b5e3031942a412`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 7.5 MB (7499015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca1de7633426f224a3c443c62bf9013fe15f93c297fc6808b67188e7ca28086d`  
		Last Modified: Mon, 07 Dec 2026 21:28:58 GMT  
		Size: 14.3 KB (14348 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3824c5a8431bdad2b93a759d0a17c40d5b208202e131c2e1f311c617b174b692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **180.7 MB (180703964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4fa9651eb0294da53188924c54d34d9de62d7f1569103d7aa40107d2ab4a263`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:11 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:11 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:26 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b40c2b7a923897e53e7afc82e9317958d8fa707f89140036c2fafe2ec469ca8`  
		Last Modified: Mon, 07 Dec 2026 21:28:44 GMT  
		Size: 54.3 MB (54306550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfb6312281b09d5eba72bdd4434dd496d4138238ec81c2369b0fe1bee6c44a8`  
		Last Modified: Mon, 07 Dec 2026 21:28:45 GMT  
		Size: 78.0 MB (77984510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2303b89d11f3536414a23014453e815d16f7eb364ec11c1877fa27acdf4526b4`  
		Last Modified: Mon, 07 Dec 2026 21:28:42 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:99c93f7ee5c687193c1b8bc256fe6e4c2ecad2b929b704eda781335d852bb9e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7519944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad981254f778ef8884e99c7dc4c00e42abab259ab4f25c903af4d79c843517d2`

```dockerfile
```

-	Layers:
	-	`sha256:82832afd91ac968068052ccb7de5d4cb5c78c65773e98e063402aecfa5892b46`  
		Last Modified: Mon, 07 Dec 2026 21:28:43 GMT  
		Size: 7.5 MB (7505478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8e898479d7cbf71fa3c26489cbf3a0044a94fb85ac6eb78b5af3a21a4759311`  
		Last Modified: Mon, 07 Dec 2026 21:28:42 GMT  
		Size: 14.5 KB (14466 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:eeb96a95b5b94c6a5abf3663f99fe53f0d7a6fa06a4e526b62bb243a49c69424
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.9 MB (188898742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:189b483b5080b8e699caf536be81fc2dbe276bc492e168f1bb3ea25f389a7635`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:39:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:39:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:39:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:39:09 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 20:39:10 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:27:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:27:28 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:27:28 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f18f5fdf76cbe5a2657aa8a7a5840693cbf0cc1cf03669f8923a92c2768001e`  
		Last Modified: Mon, 30 Nov 2026 20:40:49 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e8367ad41e03d6cccdccf2f7367d093ba4a043579d7e15fde95959a63f3635e`  
		Last Modified: Mon, 07 Dec 2026 21:28:09 GMT  
		Size: 83.8 MB (83823123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c0bfa311bd473a65a7df9182aab8c04cb33d24db5241fc0a89d211997894d76`  
		Last Modified: Mon, 07 Dec 2026 21:28:07 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:0ee8d0c9ebeffdb7a01af43c8d883caa09de5a7043498dbeb1afe9f403fc547d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7519218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c687441571a42d13af9a205f7961f7f843d30464c78224b1d165f2ee4af9e879`

```dockerfile
```

-	Layers:
	-	`sha256:6321b9015f7ecdc24040cdcd79519249be4599f78f37ed1c8e476bb14054c9bd`  
		Last Modified: Mon, 07 Dec 2026 21:28:07 GMT  
		Size: 7.5 MB (7504822 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67b39086729b37e3ff5d145fb75cc0b43b7e5631932400019dc898e04d5ce9b8`  
		Last Modified: Mon, 07 Dec 2026 21:28:07 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json
