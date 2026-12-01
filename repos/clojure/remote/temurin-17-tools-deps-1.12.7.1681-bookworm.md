## `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:52ee689621fc8573542662439e093c05326bbb303c684248eba93a10d8b236f2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:5ba90d07eaec4bc1442fd9038117dd636641b98ccd542c8c5225fac65ea2933f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.6 MB (272646052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fda3c7f32ec1273a8e26119ea0ffb02d923776a8bbe00118ebe6d1c8816d48c9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:12:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:12:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:12:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:12:33 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:12:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:12:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:12:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:12:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:12:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:12:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601c08390c969bd0fad4b894f07d978afeb01a9576ee3f89672b6f7bb2636dc3`  
		Last Modified: Mon, 30 Nov 2026 20:13:08 GMT  
		Size: 146.1 MB (146113425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b04c303eccda02c3911da332343470b6750dfa24279432be30d7a6b6554d9a`  
		Last Modified: Mon, 30 Nov 2026 20:13:07 GMT  
		Size: 78.0 MB (78004708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0040756c441405d3ec7343f7129e80b7f60a9c1d25751c762ae2e32ef374dc5`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6309409971f2570b80db0aec9515639bb9e58fa5170875aa5b63da233486bb3c`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:bff3b8c16a2059f659973021b2b8ba892d9ad7ad48666403c279771fe45af7a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7394593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:363775163c56e8e4e89afa895dabfc7549e62add26edc8fd007b16f658ce3949`

```dockerfile
```

-	Layers:
	-	`sha256:1fcba7f61aa332c5e53c7f14538e4ab9bfd09085cf3d0482cc542efaa940b973`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 7.4 MB (7378661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f0ac85d5c2aad883bdea4dd18aabb7e79e3ca015f15c49a835bf88ea195f50eb`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 15.9 KB (15932 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:72cf3b616b6b4976b7f7b731300bc063b808a486bf5e098727f2728c3977f617
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.4 MB (271394253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f41f490f0fa2e31f3c95835b8ae9abbb49510f7cc71d173979970c0eb6c21a1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:06:37 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:06:37 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:06:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:06:37 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:06:37 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:06:52 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:06:52 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:06:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:06:52 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:06:52 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a13e50ee0034be34ba56f19b1b3ad6127272dc08c5713412a7f27704ce185b34`  
		Last Modified: Mon, 30 Nov 2026 20:07:17 GMT  
		Size: 145.0 MB (144994537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97b90ac031d88de4c9243d48b505dfbb0c915681d9e6dad4317ae2c5bc6f8a09`  
		Last Modified: Mon, 30 Nov 2026 20:07:16 GMT  
		Size: 78.0 MB (77985918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a7fd73ded37c825d44f912c4d43dbfd86bd7d04811509a5cb4a91c9210fd5`  
		Last Modified: Mon, 30 Nov 2026 20:07:12 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35c5a51892108e06f9bb9a626a56daf2dd31690e14d3a922e6d10b53e58d8b69`  
		Last Modified: Mon, 30 Nov 2026 20:07:12 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:2e84b94a2362465697f45ece492cdbc1d740e6b3c16f293d9fa0a38fbe6250c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7400474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0959b870ecd319ea57c1f06921659e1fdbe95cfdc81fc4c121ac9e812103fc8`

```dockerfile
```

-	Layers:
	-	`sha256:f19006f0b57b9fa3c487e0325b68979c8c099db0d961f6f3ac14aa9c44f7228e`  
		Last Modified: Mon, 30 Nov 2026 20:07:13 GMT  
		Size: 7.4 MB (7384424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b8d7ffa24f52aaa32be0764eb91b1239ea5b556a205e78a83bb6ca0afaedab1`  
		Last Modified: Mon, 30 Nov 2026 20:07:12 GMT  
		Size: 16.1 KB (16050 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:b1d3ae9b2d01a83f52eaa6d5b0370a01845567b6fc1fc29027cb84c1641542cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.1 MB (281094905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ce55b38535d9f4cb386c9f5c03f9a2a90cceda7735a2a883287bcb6fce7b991`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 21:00:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:00:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:00:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:00:48 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 21:00:48 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:08:51 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 21:08:52 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 21:08:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:08:52 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:08:52 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46fdfa3abf194aa15e06d5abf4b601838797e30b5fb674ff0fcc6de6484911a`  
		Last Modified: Mon, 30 Nov 2026 21:04:10 GMT  
		Size: 144.9 MB (144893055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77ccc0bbb6500f82b02b33d2fbfb72d98699551b11c908e2c7dede5f47d29dec`  
		Last Modified: Mon, 30 Nov 2026 21:09:33 GMT  
		Size: 83.8 MB (83831804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2cb2e248ae44782de211b2e2a086f5895df0d4f4e5ea1711b8aebeb31523ff`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7715dbb6fa979e845e783530d4a525ef7ab34583ec57fd6f0605362522c1a92`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:0b344f0f4d9b03a9f9b97d4c6d58af1d7e48d8fb0fef725898bd022680e7c8c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7398607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c352ec500474b33f750a9216448ec8b0b418bf0e7e2b20028f35301bc185a0a`

```dockerfile
```

-	Layers:
	-	`sha256:6b106d1cf96a8d45c67dfd9814cee406612ab422faf14d347f8a00dc71be4888`  
		Last Modified: Mon, 30 Nov 2026 21:09:31 GMT  
		Size: 7.4 MB (7382627 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca95a260015834920d71a657fbc05f158cd287830f7466677dc1e9e81cf9c963`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 16.0 KB (15980 bytes)  
		MIME: application/vnd.in-toto+json
