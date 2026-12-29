<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `logstash`

-	[`logstash:8.19.27`](#logstash81927)
-	[`logstash:9.5.9`](#logstash959)
-	[`logstash:9.6.0`](#logstash960)

## `logstash:8.19.27`

```console
$ docker pull logstash@sha256:156c03160ab208229c3e0f8f53e6cb7f180649cfa22145f4f5579e8db3e92b84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:8.19.27` - linux; amd64

```console
$ docker pull logstash@sha256:8e6cb5f5b3cb7e249c47d75ffcd856d53c94604ce20c418fc068435f3e8eb9fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **541.0 MB (540958187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf6f61682567a629618f7d823bca188cc99b74cf84206a7680d9f145a525a99f`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:07:20 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Sat, 26 Dec 2026 23:07:21 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.27-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.27 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
WORKDIR /usr/share/logstash
# Sat, 26 Dec 2026 23:07:59 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:07:59 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:07:59 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Sat, 26 Dec 2026 23:07:59 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Sat, 26 Dec 2026 23:07:59 GMT
USER 1000
# Sat, 26 Dec 2026 23:07:59 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Sat, 26 Dec 2026 23:07:59 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.27 org.opencontainers.image.version=8.19.27 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-12-16T07:05:59+00:00 org.opencontainers.image.created=2026-12-16T07:05:59+00:00
# Sat, 26 Dec 2026 23:07:59 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a50a20842837205747416b32e8585da685cbcddf35b6e74ea91985a757634194`  
		Last Modified: Sat, 26 Dec 2026 23:09:26 GMT  
		Size: 59.5 MB (59539086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c033efc9d2db0366fb5a4885fce432c61725febefdcf880d41eb95f01bd0028b`  
		Last Modified: Sat, 26 Dec 2026 23:09:23 GMT  
		Size: 1.2 KB (1224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5d482fffe3499eb1deca4aee86ebaeae0acb43f561ef1e31383e2fbd682948b`  
		Last Modified: Sat, 26 Dec 2026 23:09:32 GMT  
		Size: 451.4 MB (451355547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc2d4ab51ffcb96e029c8970cceb3de8f97316d97aec6b3b20b3370d16eabdd1`  
		Last Modified: Sat, 26 Dec 2026 23:09:23 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a85ccc052e18f52d0de21fff4ca5bdcc8b8c0839c3b120357c1029a96b678fa`  
		Last Modified: Sat, 26 Dec 2026 23:09:24 GMT  
		Size: 1.6 KB (1577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:073ff18a464c8505484a1acd6b548962a2ca0c5373c80c543d667fb214117e22`  
		Last Modified: Sat, 26 Dec 2026 23:09:24 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:654b45f124d245649142b85fe850b1079b73a4a274bc14138a2e264ab6e7c43a`  
		Last Modified: Sat, 26 Dec 2026 23:09:25 GMT  
		Size: 1.8 KB (1764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d138b3722a9a30bf8afff0f507c655b7332556a9a5a68c9e0898bb090b207a`  
		Last Modified: Sat, 26 Dec 2026 23:09:26 GMT  
		Size: 6.3 KB (6297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d69320a40e63cda4cf10a6c2142e59ada680c544d4f378b65beae8128fb46473`  
		Last Modified: Sat, 26 Dec 2026 23:09:27 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ca7b70ecd6230cd4a5e89338dc46be897cdb65d72533d023fa1721a05e094d0`  
		Last Modified: Sat, 26 Dec 2026 23:09:27 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9b7e6970b758246afd2c4e5a283481f21a44b051ca8966a152995eeb70e8b62`  
		Last Modified: Sat, 26 Dec 2026 23:09:27 GMT  
		Size: 710.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.27` - unknown; unknown

```console
$ docker pull logstash@sha256:16eedfef370a9800c8d165b75118ccbcc43e032262c26fed35f34f330c5caa58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3796678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec4abbc7dd58ec25c4010ca4e7efdcf7484c83ca15ca2f13b4c3d3133569c41c`

```dockerfile
```

-	Layers:
	-	`sha256:6a5ce8dade8773b35bea94e2c122e4c7a2dec0a4979bc1b65971af9fda4ce61b`  
		Last Modified: Sat, 26 Dec 2026 23:09:23 GMT  
		Size: 3.8 MB (3760829 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93c602474c736d5c432e01ceafa6badc88e30f4481aa4d672ff62158a6058106`  
		Last Modified: Sat, 26 Dec 2026 23:09:23 GMT  
		Size: 35.8 KB (35849 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:8.19.27` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:118ab45fd6a0f626d8dd9c2ae398474a91651da841f614d58cef169619abe31c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **540.9 MB (540921661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ca1d3df52984df5b6d4884f69b555dd314757403dd707b8282f1684d23f20b8`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:12:37 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Sat, 26 Dec 2026 23:12:37 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.27-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.27 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
WORKDIR /usr/share/logstash
# Sat, 26 Dec 2026 23:13:16 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:13:16 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:13:16 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Sat, 26 Dec 2026 23:13:16 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Sat, 26 Dec 2026 23:13:16 GMT
USER 1000
# Sat, 26 Dec 2026 23:13:16 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Sat, 26 Dec 2026 23:13:16 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.27 org.opencontainers.image.version=8.19.27 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-12-16T07:05:59+00:00 org.opencontainers.image.created=2026-12-16T07:05:59+00:00
# Sat, 26 Dec 2026 23:13:16 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:840e82d6404d2f33f6be3d896fc19af40752957f739aa9ad7b0fc61c2b2468fe`  
		Last Modified: Sat, 26 Dec 2026 23:14:56 GMT  
		Size: 62.1 MB (62060935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aef6086afc377782a91d69e801fabf0dce5643e325588a6c243d79d4fa0959e`  
		Last Modified: Sat, 26 Dec 2026 23:14:53 GMT  
		Size: 1.2 KB (1224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a30a920e085ed9d1617b0eef3f7d5c6d95b1a5912db40348fa98b45ee66edff`  
		Last Modified: Sat, 26 Dec 2026 23:15:02 GMT  
		Size: 449.6 MB (449625279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b56c455fb21b73c488dc9f0d7e87ea0360b43ff462422d947d2d9317fcda7e5`  
		Last Modified: Sat, 26 Dec 2026 23:14:53 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe1f9d34018d829cfc543d419de5d50bc0946d6753c26e01fd1bcbdab50bb8c0`  
		Last Modified: Sat, 26 Dec 2026 23:14:55 GMT  
		Size: 1.6 KB (1581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8045f36e3879da0671806a440f6a90cf58c6e165338711cb61a43923d85b14d9`  
		Last Modified: Sat, 26 Dec 2026 23:14:55 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17121fe60e6aad733b493f03be7477aa638af4b027d0d72406a7551fa44bbf5b`  
		Last Modified: Sat, 26 Dec 2026 23:14:56 GMT  
		Size: 1.8 KB (1764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72fef318aa7d3ccda7261ff5088a169ad25ddc7160daba25fcd22fc1d77c5af5`  
		Last Modified: Sat, 26 Dec 2026 23:14:56 GMT  
		Size: 6.3 KB (6295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18e05ca81e9af8d5763bf1a2b9fb065da09a1de993cec4de2dbdf74a0b011aa6`  
		Last Modified: Sat, 26 Dec 2026 23:14:57 GMT  
		Size: 255.2 KB (255185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb07cf05a6a2f448c30ca001c3111eb24f65c05a623f94db8dc435822e3d2ea8`  
		Last Modified: Sat, 26 Dec 2026 23:14:57 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632c29810b86b436831aadb522f0c358b8bd01d022cdd7822afa41bfdb07fe3e`  
		Last Modified: Sat, 26 Dec 2026 23:14:58 GMT  
		Size: 710.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.27` - unknown; unknown

```console
$ docker pull logstash@sha256:32431e270b0c1e57db3dd40c4f66b0729e2a901a95828125579691269d8e39af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3797230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:813a7c74fc0249ad268d97aaf480ce9e90de0a7241c8d3c9b7aac01ed02395ae`

```dockerfile
```

-	Layers:
	-	`sha256:33f5c0e3a0ccbd8ba327a0220dd4bae8b567fa7455492826f18167808eba8052`  
		Last Modified: Sat, 26 Dec 2026 23:14:53 GMT  
		Size: 3.8 MB (3761254 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8284c28e6ae8fcf30394e9dcb54079317f865dc24a55215ea6a32c82cfede091`  
		Last Modified: Sat, 26 Dec 2026 23:14:53 GMT  
		Size: 36.0 KB (35976 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.5.9`

```console
$ docker pull logstash@sha256:8143dec0cb20731764dbac5ded3831fff6709984d11a8c29644201024ef1b0ff
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.9` - linux; amd64

```console
$ docker pull logstash@sha256:0b4a4e33b619b98f702733ad98c918d66cb607faa1e784b9c70cd3b42acae23c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **533.6 MB (533647017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93e154ee94d3cec7d937299aed4c8cd813af1b5e30dfbf0ea3eec09e964aad83`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:51:18 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:51:18 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:51:18 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 21:51:18 GMT
WORKDIR /usr/share
# Mon, 28 Dec 2026 21:51:23 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:52:12 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.9-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.9 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:52:13 GMT
WORKDIR /usr/share/logstash
# Mon, 28 Dec 2026 21:52:13 GMT
USER 1000
# Mon, 28 Dec 2026 21:52:13 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Mon, 28 Dec 2026 21:52:13 GMT
LABEL org.label-schema.build-date=2026-12-15T19:11:35+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-15T19:11:35+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Mon, 28 Dec 2026 21:52:13 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3e08550f114c85e1d47d4a7cb159319e2203c5b771191420d9d913b56d9a6ca`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 4.8 MB (4760707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a036afbfa442dc51f3af54c27fb730e70547e811a4fd89bec0d7241fd77afe6`  
		Last Modified: Mon, 28 Dec 2026 21:53:43 GMT  
		Size: 488.0 MB (487971781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0d2646cdd6e20e9abf80e0258eb00b07345f171848b2a09a18aeb0a091a59ac`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 6.5 KB (6541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fdb7942cb6d859f928ac15a8933d3ea60ea0d64c3f10f84825d5468d1b70806`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2df772e1f9741735724bea1b835321238aaec17fd62ac14d23b216f06da015`  
		Last Modified: Mon, 28 Dec 2026 21:53:35 GMT  
		Size: 352.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e86cebaf6755a20564a5cda44da6a2fb51fa137870d90d5c70912f3b2bc6e96`  
		Last Modified: Mon, 28 Dec 2026 21:53:36 GMT  
		Size: 1.6 KB (1577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f388b411706cdf714508042f13a2aa868e330f995b3248c7fdc22b141fcf598`  
		Last Modified: Mon, 28 Dec 2026 21:53:36 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68179a8dbbb2a32891699313887b0a1c3015f828f6f5f5f8dfad0541fd297ec0`  
		Last Modified: Mon, 28 Dec 2026 21:53:37 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2e52ce2a3b272c0a3d39f2fef8c84acbe96b7582e59c8a156cbc6d39d4f4e02`  
		Last Modified: Mon, 28 Dec 2026 21:53:37 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.9` - unknown; unknown

```console
$ docker pull logstash@sha256:57a2b205812b2c74dba6f0a538c8a6c47a15cc141815976162141aa1ba94ba03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2331671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc6397e78f5f5e33f47d13ed2a5dbdf232e8f6fdc1c9b06ba01fcf544f70ddb1`

```dockerfile
```

-	Layers:
	-	`sha256:bc0255345df3c7ef4e886cb9ad66bcade1aaa39fb91482a4612e46a49dc378c3`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 2.3 MB (2301471 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeb3480e83f1fe62eb1eec2333e1753cf7d82e595ebce0008a85c0e9a482e0ae`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.9` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:ac5f2da82e23fe79a8d8d5b0a601b0d9f96370c3d86f227fcd001a973092d1a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.0 MB (530039280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c9feb08c21423ead66193f58d43bd7f379875772f5a5609de735f6a1086746`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:49:39 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:49:39 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:39 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 21:49:39 GMT
WORKDIR /usr/share
# Mon, 28 Dec 2026 21:49:45 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.9-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.9 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:50:39 GMT
WORKDIR /usr/share/logstash
# Mon, 28 Dec 2026 21:50:39 GMT
USER 1000
# Mon, 28 Dec 2026 21:50:39 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Mon, 28 Dec 2026 21:50:39 GMT
LABEL org.label-schema.build-date=2026-12-15T19:11:35+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-15T19:11:35+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Mon, 28 Dec 2026 21:50:39 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc465491fefa31216f7f3c3ab22b10cd53a1b9cf39728bc8f74077eaaaec624`  
		Last Modified: Mon, 28 Dec 2026 21:52:13 GMT  
		Size: 4.8 MB (4750581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99c3bb6c66b0efebc2314430cf11f379122e6284adadba4a2734cd3cf18280b`  
		Last Modified: Mon, 28 Dec 2026 21:52:22 GMT  
		Size: 486.2 MB (486245158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b07d823ae3833fa4d5bc2beea56c7f55c61124408782f860c5cd79e354a6a2ca`  
		Last Modified: Mon, 28 Dec 2026 21:52:13 GMT  
		Size: 6.5 KB (6541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88c73027ed675112c3c4907ef5e63a1704aad3f9250b5e9fa74ef6a83f4e4e13`  
		Last Modified: Mon, 28 Dec 2026 21:52:13 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd5cab8f86b23559c024a70c23b5bd113670446b971cd54fbd3dcae68facaec`  
		Last Modified: Mon, 28 Dec 2026 21:52:14 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58534bc890c0a183e34cd059a735801327eace279fb7f6ab98ef16f521a36365`  
		Last Modified: Mon, 28 Dec 2026 21:52:14 GMT  
		Size: 1.6 KB (1578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f319c1d7d1215dacb58c66112a7d027f25a4efe021b413d9855a7f23b22255cf`  
		Last Modified: Mon, 28 Dec 2026 21:52:15 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e854db1f53799e9e0151796af4d693d338520268475ef440ac762e2862bd4990`  
		Last Modified: Mon, 28 Dec 2026 21:52:16 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5af6cd113abd503c032c5f4524076fc0514be44230141436eb30bd693996c140`  
		Last Modified: Mon, 28 Dec 2026 21:52:16 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.9` - unknown; unknown

```console
$ docker pull logstash@sha256:ccb703bf3f48da8d82fd884cadb503d0ca16e5d901a30d9f60713f07764e1946
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2330536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7fe131149ad87cab10b0b7750ecc026d41ddfb2836201bde3256461d51da235`

```dockerfile
```

-	Layers:
	-	`sha256:1eab79cd66b536b0257893e009b4d24cf5e45113f1fe32b0096186f81e9b80c3`  
		Last Modified: Mon, 28 Dec 2026 21:52:13 GMT  
		Size: 2.3 MB (2300259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e042217987bc68d87da9dacd03e088f6e97a829bd63f31a635b93759ee6fb58a`  
		Last Modified: Mon, 28 Dec 2026 21:52:13 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.6.0`

```console
$ docker pull logstash@sha256:ebf74a5667e336e4661ff66b5152fd56b20af34269a0b3ccfe37a58d0a8d4b94
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.6.0` - linux; amd64

```console
$ docker pull logstash@sha256:3c772613432051f8a7b0b2e302270f1f936caeaccc6cae6356fd57e3fbc0e34e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **534.1 MB (534061973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48b5156017993a19db01240e29f96f534219f61c43f8d3f68ebd4b845fadc212`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:51:17 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:51:17 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:51:17 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 21:51:17 GMT
WORKDIR /usr/share
# Mon, 28 Dec 2026 21:51:22 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.6.0-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.6.0 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Mon, 28 Dec 2026 21:52:12 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:52:12 GMT
WORKDIR /usr/share/logstash
# Mon, 28 Dec 2026 21:52:12 GMT
USER 1000
# Mon, 28 Dec 2026 21:52:12 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Mon, 28 Dec 2026 21:52:12 GMT
LABEL org.label-schema.build-date=2026-11-18T21:45:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-11-18T21:45:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Mon, 28 Dec 2026 21:52:12 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b953e9e0df0693700933273a9fd926894ef42228649c2a317043527d1288c6a9`  
		Last Modified: Mon, 28 Dec 2026 21:53:32 GMT  
		Size: 4.8 MB (4760733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd0e5dbea3e86d59cb33c4d0f809474be7b135843ed89089602954fe76d756b`  
		Last Modified: Mon, 28 Dec 2026 21:53:40 GMT  
		Size: 488.4 MB (488386716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:949d8f85cf520ba4953c7033ecf4b066ee4521353f65c2461eeb0d9bb82595bf`  
		Last Modified: Mon, 28 Dec 2026 21:53:31 GMT  
		Size: 6.5 KB (6537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a6d8c25603298e791e4c8d97c4ff7076963c5e57009bdaa13ec1d737cf5ba9`  
		Last Modified: Mon, 28 Dec 2026 21:53:32 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86993b937fa1ca322b3b7b73562604e95d85e5a2dc3b930a10ddaa1e7283c0d8`  
		Last Modified: Mon, 28 Dec 2026 21:53:33 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a148b29ac4e1746d400517761adf0b2a581cca1c7a5f727d59aa4595926a4fc0`  
		Last Modified: Mon, 28 Dec 2026 21:53:33 GMT  
		Size: 1.6 KB (1579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec1921f6b7c94f192171724c3ebc6ae8f420a1094e94cf4629f63b5cb3b4e8e7`  
		Last Modified: Mon, 28 Dec 2026 21:53:33 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0611edbcea622ea55f8f88a0b1c604c238537d21c8fd9d2046d377fefa477ea9`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2ada704af35e3e6513b890395c787332f2a727001d06816de9bfdbe73b418c`  
		Last Modified: Mon, 28 Dec 2026 21:53:34 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.6.0` - unknown; unknown

```console
$ docker pull logstash@sha256:b5886bf8457925deb7e007ff541cc2999498a1ef8521b25b632678057bfd4552
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5be1acb3980193264d529c22785ff96f6be5eb62dc0296f91515be8231a4cb0`

```dockerfile
```

-	Layers:
	-	`sha256:55d856b9c8dca7829c17d95d4c5f2ae50a0952093eca386ddae174a3a48dec14`  
		Last Modified: Mon, 28 Dec 2026 21:53:32 GMT  
		Size: 2.3 MB (2299052 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3d144ea16f10825913292c45af3a2f3925a02fc1c70571dcae345ed0218368`  
		Last Modified: Mon, 28 Dec 2026 21:53:32 GMT  
		Size: 30.2 KB (30199 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.6.0` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:02f364b1e3b73b36298a481c015659b574fcd4ec6df94795f8f94272144b32ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.5 MB (530473761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8683bd95b10d758b00a304384f099b9f2deb81e543466d461f2d21e1e47d7fc5`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:50:18 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:50:18 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:50:18 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 21:50:18 GMT
WORKDIR /usr/share
# Mon, 28 Dec 2026 21:50:23 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.6.0-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.6.0 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
WORKDIR /usr/share/logstash
# Mon, 28 Dec 2026 21:51:17 GMT
USER 1000
# Mon, 28 Dec 2026 21:51:17 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Mon, 28 Dec 2026 21:51:17 GMT
LABEL org.label-schema.build-date=2026-11-18T21:45:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-11-18T21:45:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Mon, 28 Dec 2026 21:51:17 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4e7f0428da6ab27a647fae449bccbdff9dd12acb856eb52db3cfffa4ced623`  
		Last Modified: Mon, 28 Dec 2026 21:52:56 GMT  
		Size: 4.8 MB (4750605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:995bc3c504f363726edc73b45824306bd20e1549cb130047b573f791400d4e71`  
		Last Modified: Mon, 28 Dec 2026 21:53:04 GMT  
		Size: 486.7 MB (486679615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b42b1c43d6c5e542576bffd6425ab3b85d042a36fbb1eb848d27aca950db9ece`  
		Last Modified: Mon, 28 Dec 2026 21:52:55 GMT  
		Size: 6.5 KB (6540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42f45b6c72257e3f4f24c9776e6ebe020373f8b8fedabbfce2e462e2998a94cb`  
		Last Modified: Mon, 28 Dec 2026 21:52:56 GMT  
		Size: 255.2 KB (255185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c2588b7e36f7f383412983c3e5938fe26f2d6ab469635b65b6ebff686306663`  
		Last Modified: Mon, 28 Dec 2026 21:52:57 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2582a46beb3800d97edf3b6e9f822ec4aeea93bd185f7233f477b6cb3e20caed`  
		Last Modified: Mon, 28 Dec 2026 21:52:57 GMT  
		Size: 1.6 KB (1578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31590650cecedeba11f577ed0c60b59b85ffdaaaddd04f7584c1939537dd8b17`  
		Last Modified: Mon, 28 Dec 2026 21:52:57 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67bd0be977c5219dc7dc4e612b7f8623801e458da8b6266282cbcad65c905b12`  
		Last Modified: Mon, 28 Dec 2026 21:52:58 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fa884ffaf241c0208b605e739b218aeb2a4c78008e71ac3117708a53b90a9be`  
		Last Modified: Mon, 28 Dec 2026 21:52:58 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.6.0` - unknown; unknown

```console
$ docker pull logstash@sha256:cda159ff89bdaf7035017aaa763a2c80bc9aa95bec42324ae79ecc603433eb7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2328117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffa688f7240cea2d03b2de830387e124686c261b8dc1a1bc927ddf1ab829a9e8`

```dockerfile
```

-	Layers:
	-	`sha256:31f74734ba98109f3d9793fc3ce584d9e44472743f8fbfd57ef5454be736ea75`  
		Last Modified: Mon, 28 Dec 2026 21:52:56 GMT  
		Size: 2.3 MB (2297840 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9100fd7c395dd5e49b1a85dff6b9ef63cc4b1c053e00f076e5ae9cc03267bb54`  
		Last Modified: Mon, 28 Dec 2026 21:52:56 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json
