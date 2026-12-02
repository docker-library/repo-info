## `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:0b4460b5e034dfaa13356d224a6c5f3126d0f7cda7f03ccc6928eff0ed214594
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:d60b807f3ad08767cf9af474d9986881bfdecd2194bc970dd0861d2ba7aae77b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.4 MB (188408219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2c6b768e81cb50f69a40362260c46a3be9cda0615f36adab3ac08d577d97a6c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:36:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:13 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:13 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:36:13 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:28 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:28 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:28 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:28 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:28 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc205f922f4e06f11b7fbbe9ea2e978b1ad52388184d7a9b3b6f613c09479545`  
		Last Modified: Wed, 02 Dec 2026 06:36:50 GMT  
		Size: 93.6 MB (93649645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f961b9fcf45120ef0f65ea08bc428d9d8fbc2fd6a7c554e24907682625f9002`  
		Last Modified: Wed, 02 Dec 2026 06:36:49 GMT  
		Size: 66.5 MB (66509074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2df5546173921b39595837ddd2ee9a7a12a36e7bbf47f76c32f90c37d6c87df`  
		Last Modified: Wed, 02 Dec 2026 06:36:46 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed579246fd4aa873b2896762031f270cada5cd97260508ee360d50140d53760d`  
		Last Modified: Wed, 02 Dec 2026 06:36:46 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:016533544eaf062c9e039e5e50d3f1bc99ce3f9ffc030028dd38c1fcce1eb1db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:364fbbf883aa484cf29f38705be956c5cbe81d12d31dbcb411ad6d4e4d8413dd`

```dockerfile
```

-	Layers:
	-	`sha256:241c3ff1bc3c2bc255b9af32e9acf1988c7d4a36a56929e28f7ab9145cacd794`  
		Last Modified: Wed, 02 Dec 2026 06:36:46 GMT  
		Size: 5.1 MB (5081779 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba5fbd9ca64f0045d47d5a1df46d7952afaf6e58fb6f3d7fd30687a9d40a10ab`  
		Last Modified: Wed, 02 Dec 2026 06:36:46 GMT  
		Size: 16.0 KB (15983 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:058fab79af22d85fc334cdbc7189efe45b6c3e70fa8050c7f237bcff09944094
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187305755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e548af8c2e89e41ccafc07af1dbc8bb62ff91a46afabb8d081853919f46de56`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:36:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:48 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:36:48 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:37:04 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:37:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:04 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:04 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be651f7fa9f87bd8f552596a9328105f03273aa2c2d1baa37b4086eb351a2fe`  
		Last Modified: Wed, 02 Dec 2026 06:37:26 GMT  
		Size: 92.7 MB (92662993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb508db82c29b88d097cf1fc5f90d2902864fef20e0db44cbcad0e5416b87837`  
		Last Modified: Wed, 02 Dec 2026 06:37:26 GMT  
		Size: 66.5 MB (66496915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bc62e76fba1a4f219ddb2dad7cb70ec34d1b32820dd0e6ab9f1800ce73b938c`  
		Last Modified: Wed, 02 Dec 2026 06:37:23 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef573d0c8dd0ab662ddf111adcf346b9a211f6fe35bd606618925b05dd48b149`  
		Last Modified: Wed, 02 Dec 2026 06:37:23 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:31c9c9c6e85b6d0510e4e6df3de6d43fd9417a7d61882a1493d035b792d8d5ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5103638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0e5b6c3a16a166721ebaef94312e7ea7c282e25d15c726d80ba54742a696293`

```dockerfile
```

-	Layers:
	-	`sha256:aca098a89bce0268c1e77f0b69c3edccbd5b258dde77f47580c6a09b194bb66d`  
		Last Modified: Wed, 02 Dec 2026 06:37:23 GMT  
		Size: 5.1 MB (5087537 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:443df78303e344e994af7acd60177dc2e3db456f1d9236d66dfa8c75a2d953b7`  
		Last Modified: Wed, 02 Dec 2026 06:37:23 GMT  
		Size: 16.1 KB (16101 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:657a2dbbb4117bc0aa04b30bece64004a86dc087379d8b5263a07d1617c883a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.4 MB (196369950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d67eabf99c85dc8d4f7c8cd356bb0de6556f4bc7463325c1dbbe4a7983021e99`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:24:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:24:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:24:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:24:33 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:24:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:40:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:40:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:40:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:40:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:40:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ada467e15cfebf01bdaba8cddd0a4b267eefadbe3fcbec0e179b4711d3dea1`  
		Last Modified: Mon, 30 Nov 2026 23:27:30 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778135bbaaf4abd4720261ab6d46e3247c7155ebcd97010ba1637f7dabd4412b`  
		Last Modified: Mon, 30 Nov 2026 23:41:16 GMT  
		Size: 72.3 MB (72341608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c1bb297979d0424a9657a16a414660e4538afd60d08f48ea352b632f7ddd09`  
		Last Modified: Mon, 30 Nov 2026 23:41:15 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886025a6c14c4788a769854e15ea6d0c41a60f5073095c30e68e7482c16bf12d`  
		Last Modified: Mon, 30 Nov 2026 23:41:15 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:de8453a8b36387c75cf220c497118c556e8a44e205f27425cef5b45d9c2f5c67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5085043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:733227371e9af513cb3a45880eb4f5c2af5456eab40f7a8d374872b96599acbf`

```dockerfile
```

-	Layers:
	-	`sha256:ae74f5439967d691655e19d78ef4028f6f8c0a015b82b655f904b5e9323b9445`  
		Last Modified: Mon, 30 Nov 2026 23:41:15 GMT  
		Size: 5.1 MB (5069012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb89c90e5d024ee67f08654182462fd2e81f222cc0b9dba25f060eafab209633`  
		Last Modified: Mon, 30 Nov 2026 23:41:14 GMT  
		Size: 16.0 KB (16031 bytes)  
		MIME: application/vnd.in-toto+json
