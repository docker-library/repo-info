## `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:e03afdad01376e280db0fbde8ed6f49169f73cd3ffe1aea93491ccce2dc748b0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:01c2619db6ec95e22e01dc6b71d455536398482d89205dc01f8f6030c2d630c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.0 MB (284972873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a09d75a09801d62ef74c8c9013970130c80853bfe55f64c99478b14c76fd354`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:33:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:42 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:33:42 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:56 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:56 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:56 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:56 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:56 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782f15420fe2a40f640bc6e73d068831f69f0cc9c86518a3f50b96fc4b503e9d`  
		Last Modified: Wed, 02 Dec 2026 06:34:21 GMT  
		Size: 158.4 MB (158440893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ac3154842abad054794653227734802036cba7489f395f804a282e1a8b4f369`  
		Last Modified: Wed, 02 Dec 2026 06:34:19 GMT  
		Size: 78.0 MB (78004060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80d25c4aacb8e8794528537e48e5cbd10891bdadaf2e35db1082ddb7e84b48fe`  
		Last Modified: Wed, 02 Dec 2026 06:34:16 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d0b85d7faae489ac819ee2f1325ac22c57c4610debfbff120e3537310efca37`  
		Last Modified: Wed, 02 Dec 2026 06:34:16 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:913ed97ab3586d4abca035a158e1ceb791bcf65d3a90ee5771080aa636996e90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7397813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d593d8b53bcd886478f72ed52ba9142a528c7e5720e5dca35b663703a83d335c`

```dockerfile
```

-	Layers:
	-	`sha256:1510ec9f1944272433438763715cd611b9231f5be30cde74d8e12ae9c8641c20`  
		Last Modified: Wed, 02 Dec 2026 06:34:17 GMT  
		Size: 7.4 MB (7381197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a117d5c9c609131410c21c76fb64abc39096e04e1fb72e858b05ec8004a174d`  
		Last Modified: Wed, 02 Dec 2026 06:34:16 GMT  
		Size: 16.6 KB (16616 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2ba6786025507aa92cc02cbf8238efab9489fe707825d69443b2214520a67db1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.1 MB (283120440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70348de466284903f31034d6e176f45ca7c95bc94c7fd4443415fcb833ec794c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:04 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:34:04 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:19 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:19 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddabcb3e4a35cfb677214adb1d3601731cc8bdeaf75233969dbec16e50ae7b8b`  
		Last Modified: Wed, 02 Dec 2026 06:34:45 GMT  
		Size: 156.7 MB (156720640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b1f3446107cdfafdb71b7432439499bd83fcf905756730a2f73aaa49061480`  
		Last Modified: Wed, 02 Dec 2026 06:34:43 GMT  
		Size: 78.0 MB (77986001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee0b06bfba0c5637dcd1e0d67da79ec425b90e6747778499425e42f12a7bafc4`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d105bd9c5963e355af247a270bbc3871cd37a7c9b18280386a64fec2e3d1ce81`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c4e6e9a61a9a4f7d999044b8f7d699da7d8983d71b035d5e4bb6604bff6c4f0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7403741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7855ad3b51bcbc49758fb85f88b717fe6fcacea286d89d42c72ca35104b5a525`

```dockerfile
```

-	Layers:
	-	`sha256:9348219d1410f5d28ab822655ec4f2172ca0c2c57349a98607dfd01b7b53a30a`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 7.4 MB (7386984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10547460d85abda3c8d2c33643dd4a514af442fa18d677d598c885edaaa55c58`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 16.8 KB (16757 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:3edb5b216fd7a82e60dac35f317fc5cace590dc51f6e28fe52e74a97dc4c6458
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.8 MB (293798625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df11ac93e2ec7e0e69368729ca9b030cb18ace2cff3148fb9af9e65b91acac11`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:43:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:43:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:43:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:43:22 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 22:43:22 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:07:47 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:07:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:07:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:07:48 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:07:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2dfb866d755750e4603d96918584f5fcac84a3930f242c018d7a12c390f9866`  
		Last Modified: Mon, 30 Nov 2026 22:46:47 GMT  
		Size: 157.6 MB (157596499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60c9632a0993a59f23cc01ae8beecf26d9cd4d7ca1698ca4de156b40858ec40a`  
		Last Modified: Mon, 30 Nov 2026 23:08:28 GMT  
		Size: 83.8 MB (83832083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd4b1e213ba71c1cd31bb92e0c7bacb324dcfc40d737e7f6dce0be6e2b2506`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a98747be7b62e5773e10956c00e531f28a3302424cb9b360a9eef5105b873ff`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:cc204afa36c7db85272872ec55624c810cf8012e7a95401b4da33b7008f2e82a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7401851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5116c518cd1aa0996852e3785038726cbab22cc253ce0a314b9a9572a84e72a`

```dockerfile
```

-	Layers:
	-	`sha256:2a21a9a75f64b687429462e149950174079d7c494f6593c778c062468a813e44`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 7.4 MB (7385175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71f35e65f09852a3902a70fb221cca61d3346ebe54ab491bf6c6c2075d36dcd1`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 16.7 KB (16676 bytes)  
		MIME: application/vnd.in-toto+json
