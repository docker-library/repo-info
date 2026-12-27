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
$ docker pull logstash@sha256:359a79a31f1f176425c96df2367654d8d8fa06e87151dcd6142d53224e70415b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.9` - linux; amd64

```console
$ docker pull logstash@sha256:6381ad45f82682e693e75e0c1a23e387a999af5eafa3f5cc27c7d7997e4b84a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **534.4 MB (534424890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cfe54bb9a63c35038a66e5c18a8cc5ca3bbc14a22155c67a3a64425fa2561c8`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:29:38 GMT
ENV container oci
# Thu, 17 Dec 2026 08:29:39 GMT
COPY dir:57fc1d144984b8b54218bc8ba1b9669482a2a80ed89df3e0a983771dd11124e5 in /      
# Thu, 17 Dec 2026 08:29:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:29:39 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /root/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:28:39Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:28:39Z" "architecture"="x86_64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:28:39Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Sat, 26 Dec 2026 23:07:00 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:07:00 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:07:00 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 23:07:00 GMT
WORKDIR /usr/share
# Sat, 26 Dec 2026 23:07:04 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Sat, 26 Dec 2026 23:07:29 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.9-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.9 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Sat, 26 Dec 2026 23:07:29 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Sat, 26 Dec 2026 23:07:29 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Sat, 26 Dec 2026 23:07:29 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Sat, 26 Dec 2026 23:07:30 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Sat, 26 Dec 2026 23:07:30 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Sat, 26 Dec 2026 23:07:30 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Sat, 26 Dec 2026 23:07:30 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:07:30 GMT
WORKDIR /usr/share/logstash
# Sat, 26 Dec 2026 23:07:30 GMT
USER 1000
# Sat, 26 Dec 2026 23:07:30 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Sat, 26 Dec 2026 23:07:30 GMT
LABEL org.label-schema.build-date=2026-12-15T19:11:35+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-15T19:11:35+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Sat, 26 Dec 2026 23:07:30 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a393f727db447ae268a8ec4ed11d3f46ff4840f6d6be347c4d2d5095f16c6d83`  
		Last Modified: Sat, 26 Dec 2026 23:08:49 GMT  
		Size: 5.6 MB (5557470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daf9cf31b3cb79e02ee3704d78907e4fd9bdf7bafb807695c6e2eb8810daef8f`  
		Last Modified: Sat, 26 Dec 2026 23:08:58 GMT  
		Size: 488.0 MB (487973158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7a8d6daba410f6caaa0ee1b129bc09ec7a418cb141e8cfbf5c88932cab4e4cd`  
		Last Modified: Sat, 26 Dec 2026 23:08:49 GMT  
		Size: 6.5 KB (6538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a713e5a8f3f571674b6e61bc43cadceef893ebb8e2423e1fa4a334ebae896d2d`  
		Last Modified: Sat, 26 Dec 2026 23:08:49 GMT  
		Size: 255.2 KB (255183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6110e6bcaf08c1c0ee38a8fa8484a9c57d5c6bae83f35eb4011ecb6a8e91ef89`  
		Last Modified: Sat, 26 Dec 2026 23:08:50 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072a9b47f8e7f4bb7e67ed5808cd2fb5f9d8506791907e53a8a2a270f2e6a7c7`  
		Last Modified: Sat, 26 Dec 2026 23:08:51 GMT  
		Size: 1.6 KB (1577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39614249a5f20fe9799bcc93ffdb359c04b185b5b937b8faa2764e0c9a23a5db`  
		Last Modified: Sat, 26 Dec 2026 23:08:51 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b523c318795ca73cdd449f1e970469b1bb29b1c1e4aa726ca96271533f86e42c`  
		Last Modified: Sat, 26 Dec 2026 23:08:52 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a2410fb74c782b4c4aac817663f9a77bc10b263d620c8742d4c24b511b51f98`  
		Last Modified: Sat, 26 Dec 2026 23:08:52 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.9` - unknown; unknown

```console
$ docker pull logstash@sha256:d989bf464c71c1d48ba84a44f06b76465be7237a43cf719d3b387add39e096ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2352645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4518437d2adfeb14cfa1c61e01d43cfc69792736fb1b13d5a93518f84d4f0622`

```dockerfile
```

-	Layers:
	-	`sha256:7de91abb73d0b3fcdd853b6accf0e97704759031b8d413cd3ad3e51a8482bbaa`  
		Last Modified: Sat, 26 Dec 2026 23:08:49 GMT  
		Size: 2.3 MB (2322445 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c7c1cfbd8635206162cba9c125e86edeb6dc227513bb86e96bec7f0da66905b`  
		Last Modified: Sat, 26 Dec 2026 23:08:49 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.9` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:ff5c5d79834dd68cd41863cecebfeadfbc453837381d9e2bd911860059f1c9f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.8 MB (530816031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:647c66eb49340b5b1b847a7fcbec5d5e72a507003fd0f3459a91f6a677cae292`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:30:48 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:30:48 GMT
ENV container oci
# Thu, 17 Dec 2026 08:30:49 GMT
COPY dir:100fcda4b6f33b01166054a872615cbe6ec230ef8e99418d9362016e067eb639 in /      
# Thu, 17 Dec 2026 08:30:49 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:30:49 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:30:50 GMT
COPY dir:24248e9db5f508d12e0aa87bab1c74af11e534c46b4461c2b1cbf4e0b7313ed7 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:30:50 GMT
COPY dir:24248e9db5f508d12e0aa87bab1c74af11e534c46b4461c2b1cbf4e0b7313ed7 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:30:50 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:30:15Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:30:15Z" "architecture"="aarch64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:30:15Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Sat, 26 Dec 2026 23:13:19 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:13:19 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:13:19 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 23:13:19 GMT
WORKDIR /usr/share
# Sat, 26 Dec 2026 23:13:23 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.9-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.9 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:14:12 GMT
WORKDIR /usr/share/logstash
# Sat, 26 Dec 2026 23:14:12 GMT
USER 1000
# Sat, 26 Dec 2026 23:14:12 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Sat, 26 Dec 2026 23:14:12 GMT
LABEL org.label-schema.build-date=2026-12-15T19:11:35+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-15T19:11:35+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Sat, 26 Dec 2026 23:14:12 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faf56bb3d86c31a3274f353c3ce6596e71266122f9e259fb7e9e334bf1de0c53`  
		Last Modified: Sat, 26 Dec 2026 23:15:49 GMT  
		Size: 5.6 MB (5556170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65a213e3254e78c906c8e2cfc528e00186863db9720589bfe74ba128ced2cba`  
		Last Modified: Sat, 26 Dec 2026 23:15:58 GMT  
		Size: 486.2 MB (486245038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239e2a2e9a1c111b2d9ba87c4cd77e8a66fd59e326a9aad59433851627e4c235`  
		Last Modified: Sat, 26 Dec 2026 23:15:49 GMT  
		Size: 6.5 KB (6544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4346048cf632e6d3f3fd748d0d436a97a5670602b69ddce762669325acc2de2`  
		Last Modified: Sat, 26 Dec 2026 23:15:49 GMT  
		Size: 255.2 KB (255188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2469949098330b8b89f15a193cccc6820c454e57afa22f8fa170c4ec6bc7747`  
		Last Modified: Sat, 26 Dec 2026 23:15:50 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9167497412337d0eb14d5ae5732c6223b2a5b56b61674445239679b33284eca4`  
		Last Modified: Sat, 26 Dec 2026 23:15:50 GMT  
		Size: 1.6 KB (1574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8d176a5403f0885ccfe2992ad725950f2650d3c070e7517fdb6a9fc8187936`  
		Last Modified: Sat, 26 Dec 2026 23:15:51 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4973a6a6f0f695721e2589fbcdb207acc5689b5fc1aa4ed37a0b81e49078e123`  
		Last Modified: Sat, 26 Dec 2026 23:15:52 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69f95a6f3b90c5174622666d7e560a7820f460748fccc16c5d0248268bf396f6`  
		Last Modified: Sat, 26 Dec 2026 23:15:51 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.9` - unknown; unknown

```console
$ docker pull logstash@sha256:912efd8f71a2bce69f947962efc2942d7af3e2efa8b1a1263f79db0e94bea12b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2351509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db48620a8ebbace3694823d9009bec2289a1c8366eefbff4317f013ef57c5867`

```dockerfile
```

-	Layers:
	-	`sha256:e79839bfb9057783d1f6a5e47ad7dda767a8fd50ae591818636018748934040d`  
		Last Modified: Sat, 26 Dec 2026 23:15:49 GMT  
		Size: 2.3 MB (2321233 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f00c21394f7af6886e1ddeb777948c101793f2e9ec2813f7562e88ddbe21b3c`  
		Last Modified: Sat, 26 Dec 2026 23:15:49 GMT  
		Size: 30.3 KB (30276 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.6.0`

```console
$ docker pull logstash@sha256:9c8036b669ee6f12bb76653bd60f0311d1978671487e0b426148130105edae87
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.6.0` - linux; amd64

```console
$ docker pull logstash@sha256:063f4277703e82b6756072e808364bbb1495d8dcc925215e6c15614cbd4fc019
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **534.0 MB (534039388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbd6212c668f0ff76ebda6a55a03735a684a9a28dc71653abd1e2b43f0f171ab`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:29:38 GMT
ENV container oci
# Thu, 17 Dec 2026 08:29:39 GMT
COPY dir:57fc1d144984b8b54218bc8ba1b9669482a2a80ed89df3e0a983771dd11124e5 in /      
# Thu, 17 Dec 2026 08:29:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:29:39 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /root/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:28:39Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:28:39Z" "architecture"="x86_64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:28:39Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:29:58 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:29:58 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:29:58 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 18 Dec 2026 21:29:58 GMT
WORKDIR /usr/share
# Fri, 18 Dec 2026 21:30:02 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.6.0-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.6.0 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:30:26 GMT
WORKDIR /usr/share/logstash
# Fri, 18 Dec 2026 21:30:26 GMT
USER 1000
# Fri, 18 Dec 2026 21:30:26 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 18 Dec 2026 21:30:26 GMT
LABEL org.label-schema.build-date=2026-11-18T21:45:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-11-18T21:45:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 18 Dec 2026 21:30:26 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ff947ea22658adbaf2fd4a255a3f3735732f62c6f670c45b11a0863f5630bf5`  
		Last Modified: Fri, 18 Dec 2026 21:31:49 GMT  
		Size: 4.8 MB (4759360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15694e35796974311be45bf3c14725c8a22f7a6869eb953a4ed665446c946e25`  
		Last Modified: Fri, 18 Dec 2026 21:31:58 GMT  
		Size: 488.4 MB (488385763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7af183feadcad7bb92899942aa8b31d875047438e24dd09cbcc3e9fa8f46f097`  
		Last Modified: Fri, 18 Dec 2026 21:31:48 GMT  
		Size: 6.5 KB (6541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:897096e6267d2caf8635ebe7a7c594b3a2c5b330c34f01238bd3fac8b4e8af2f`  
		Last Modified: Fri, 18 Dec 2026 21:31:48 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae954402d3384f0eeec6120701f2d98629d2fed52856ddc1c785a1e5aec0140b`  
		Last Modified: Fri, 18 Dec 2026 21:31:50 GMT  
		Size: 352.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:041abc5c075cd10b938d0e7d4654b028db729504ee9c9d6c0fcb0b6c0e56ebd2`  
		Last Modified: Fri, 18 Dec 2026 21:31:50 GMT  
		Size: 1.6 KB (1576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dae7b3a417136bc5d562781276db08777337f74c6e8df586e7dfb4563f0f13d0`  
		Last Modified: Fri, 18 Dec 2026 21:31:50 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f930e13b1bea0940fd92d5657746c8a8f06deb4bf1553df482e13fe77a45bc6`  
		Last Modified: Fri, 18 Dec 2026 21:31:51 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba82b29e2140c73cba4028d1d5775fea2be759a9917098c63fdfff4cd731bfbc`  
		Last Modified: Fri, 18 Dec 2026 21:31:51 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.6.0` - unknown; unknown

```console
$ docker pull logstash@sha256:a5fd6432f9b42d2aa1178f4d114fc4751f3f6935aaa88220a961073cdecf6177
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0cf9fbe9b5fb17ee7007e41240be446809e7d0038986187f0c7c007a78446cc`

```dockerfile
```

-	Layers:
	-	`sha256:f3b9e8295190b5cef46bd593198438b0a86e5ef48bcf63199d29df7d3844771b`  
		Last Modified: Fri, 18 Dec 2026 21:31:48 GMT  
		Size: 2.3 MB (2299042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1814ac00f0c2fd9715d5cd01bad555ca83c3cd5dd05025d91e388c44dfbb37cb`  
		Last Modified: Fri, 18 Dec 2026 21:31:48 GMT  
		Size: 30.2 KB (30199 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.6.0` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:3f2d7ecac63fb0576cac3ccc1f44c28a2944ced2812cad79c11a135baeab72c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.4 MB (530447881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8b861868bee930c3c126dc0ecb36fe0e4d0f1bcecddaa579c45646a5f56576d`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:30:48 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:30:48 GMT
ENV container oci
# Thu, 17 Dec 2026 08:30:49 GMT
COPY dir:100fcda4b6f33b01166054a872615cbe6ec230ef8e99418d9362016e067eb639 in /      
# Thu, 17 Dec 2026 08:30:49 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:30:49 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:30:50 GMT
COPY dir:24248e9db5f508d12e0aa87bab1c74af11e534c46b4461c2b1cbf4e0b7313ed7 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:30:50 GMT
COPY dir:24248e9db5f508d12e0aa87bab1c74af11e534c46b4461c2b1cbf4e0b7313ed7 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:30:50 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:30:15Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:30:15Z" "architecture"="aarch64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:30:15Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:41:26 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:41:26 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:41:26 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 18 Dec 2026 21:41:26 GMT
WORKDIR /usr/share
# Fri, 18 Dec 2026 21:41:29 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:42:20 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.6.0-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.6.0 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:42:21 GMT
WORKDIR /usr/share/logstash
# Fri, 18 Dec 2026 21:42:21 GMT
USER 1000
# Fri, 18 Dec 2026 21:42:21 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 18 Dec 2026 21:42:21 GMT
LABEL org.label-schema.build-date=2026-11-18T21:45:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-11-18T21:45:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 18 Dec 2026 21:42:21 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f62205eacc152378516ec2516ce692d873a332ebc34782995af571c9d09dceba`  
		Last Modified: Fri, 18 Dec 2026 21:43:54 GMT  
		Size: 4.8 MB (4752757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91e7c1ebde05030b49d3bec1f3a96a5a552874da309e38bc6820a906a4bcfc88`  
		Last Modified: Fri, 18 Dec 2026 21:44:04 GMT  
		Size: 486.7 MB (486680324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:932bd248a6fd29fccee8e70c32bd80d70bdd9c713080f904888a506a7401ac83`  
		Last Modified: Fri, 18 Dec 2026 21:43:54 GMT  
		Size: 6.5 KB (6535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa5189de6c4953b40bd8f6dc6f840952652b92b3bbb39b0ad4379409a9a8593`  
		Last Modified: Fri, 18 Dec 2026 21:43:54 GMT  
		Size: 255.2 KB (255180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35436f7edff6b1c6b1f0693d29f0fe3537c8e5da2c0ef202886a93eaf6f6eb7c`  
		Last Modified: Fri, 18 Dec 2026 21:43:55 GMT  
		Size: 351.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a38d01fdf76ee8fc4c7b45679708931d504ec0a06a9e780dc25b8847b6a99a`  
		Last Modified: Fri, 18 Dec 2026 21:43:55 GMT  
		Size: 1.6 KB (1575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:984f33cdee33a89b3dfc2b583791a6edfaebc8b94996cfc9fe5587d809834870`  
		Last Modified: Fri, 18 Dec 2026 21:43:55 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3984fa3470b054808c5430eb3bfadd052f554953a6dcb5eb1500f02dde9561a`  
		Last Modified: Fri, 18 Dec 2026 21:43:56 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cec1f35988ae02f884dae73467f2987804f61097536dcb15e8f544c2eea8711b`  
		Last Modified: Fri, 18 Dec 2026 21:43:56 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.6.0` - unknown; unknown

```console
$ docker pull logstash@sha256:66791d983cc987bbe7e0f00faf75b124db3e44f7b22c278d1cbe2713e500a201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2328107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a1c53e5a5649d03b27e7c38bdaaa91d15fd444bf50495bc334fa678fb76470`

```dockerfile
```

-	Layers:
	-	`sha256:a88db15660142f96dd4724001823d9aedbf11d2a871f1ceb45e456e12547a2e9`  
		Last Modified: Fri, 18 Dec 2026 21:43:54 GMT  
		Size: 2.3 MB (2297830 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:749c13f46d8462a394439ba24c794b2f6980b72e08cdf184b998f9139ca2c253`  
		Last Modified: Fri, 18 Dec 2026 21:43:54 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json
