<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `logstash`

-	[`logstash:8.19.26`](#logstash81926)
-	[`logstash:9.4.10`](#logstash9410)
-	[`logstash:9.5.7`](#logstash957)

## `logstash:8.19.26`

```console
$ docker pull logstash@sha256:e3c4eb3c24815a7a18b64892c0251cebf79c3a64b6eb3c3b0227aed1f054fa2d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:8.19.26` - linux; amd64

```console
$ docker pull logstash@sha256:a1dd76dde8de8ccd27e908ad7d719ef179399d64585ff1b81c45fa7ba01287e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.6 MB (532562375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b2967f813f18ba77e2be993e6962d53efb8aa15a967301e1175ecf85d949755`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:31 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Wed, 02 Dec 2026 05:16:32 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.26-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.26 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
WORKDIR /usr/share/logstash
# Wed, 02 Dec 2026 05:17:10 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 05:17:10 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:17:10 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:17:10 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Wed, 02 Dec 2026 05:17:10 GMT
USER 1000
# Wed, 02 Dec 2026 05:17:10 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 02 Dec 2026 05:17:10 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.26 org.opencontainers.image.version=8.19.26 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-11-18T21:52:01+00:00 org.opencontainers.image.created=2026-11-18T21:52:01+00:00
# Wed, 02 Dec 2026 05:17:10 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a49270a7e7a0211235e09589a76474a814c72196dc0c1ad3eff3c396ab51a4`  
		Last Modified: Wed, 02 Dec 2026 05:17:49 GMT  
		Size: 51.5 MB (51503126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efd33a5cc828c1b198c397579d8d31721f4f64df82a97c2b64801984e7a6e4dc`  
		Last Modified: Wed, 02 Dec 2026 05:17:46 GMT  
		Size: 1.2 KB (1225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e814f6e68dc9eaf212627004e69d01164eff79e0e6a40f9a05b7d8ba210e6287`  
		Last Modified: Wed, 02 Dec 2026 05:17:55 GMT  
		Size: 451.0 MB (450997690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8154c76e21bcf1b76e8e2db502c3c1620ffb8dff1ccc657b76b23e552159e20a`  
		Last Modified: Wed, 02 Dec 2026 05:17:46 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecdbda9f7934cf8c85fab4fd93f43309aacf7839fbcb63c4f56f26ef0b583c71`  
		Last Modified: Wed, 02 Dec 2026 05:17:47 GMT  
		Size: 1.6 KB (1581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b34d522da17192e02ed19b38c6c474e358cf63140ba622f9c4cc02113d9c0f30`  
		Last Modified: Wed, 02 Dec 2026 05:17:47 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8994f16b85ddc403b8b56cd32684afe9abae5fe4afe0972274e80dd085411052`  
		Last Modified: Wed, 02 Dec 2026 05:17:48 GMT  
		Size: 1.8 KB (1765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65f2e5dfe5950a0dc94d7b4739d9e77f740e1bfe16860a6abad606186c991118`  
		Last Modified: Wed, 02 Dec 2026 05:17:49 GMT  
		Size: 6.3 KB (6297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb9218cef22ec9b3de68c29ca3cc316ac6e98745a88b930d5bd52c87bb2e33b4`  
		Last Modified: Wed, 02 Dec 2026 05:17:50 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57746ce0d014497f5fa1398aaf3ad547c5f548cd25e7f478fe924ac16f088d87`  
		Last Modified: Wed, 02 Dec 2026 05:17:50 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d54c5f4eace72d2870d1c2a89ca11c228d23ce2d41777dd94abca4f0e2150d3d`  
		Last Modified: Wed, 02 Dec 2026 05:17:50 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.26` - unknown; unknown

```console
$ docker pull logstash@sha256:ba101e414216a0aac3da1ded926e6a493dedbe47bdb62b7c07975c061895c73f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3633951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fec6ff2e3e7de312b058008bdb8c10962d32fcab77eff0f72550a6a1794df258`

```dockerfile
```

-	Layers:
	-	`sha256:b68e8658c27ece3baf432f6e3dc0fa215777da43e7250c2d52b73f0520317eb0`  
		Last Modified: Wed, 02 Dec 2026 05:17:46 GMT  
		Size: 3.6 MB (3598102 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:effffa0fbf89a150b3667ab0de951e2e9085c778f53a323225d7589ee7697e20`  
		Last Modified: Wed, 02 Dec 2026 05:17:46 GMT  
		Size: 35.8 KB (35849 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:8.19.26` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:ab428bfbe1623ee29071f24e019464912b624d630900c660625a2266a92a932e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.5 MB (532528283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:994e58d6c57e88d1eea2d0056dea093808345976e46ccf8d57cac6de87363c09`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:26 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Wed, 02 Dec 2026 05:16:27 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.26-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.26 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
WORKDIR /usr/share/logstash
# Wed, 02 Dec 2026 05:16:46 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 05:16:46 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:16:46 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:16:46 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Wed, 02 Dec 2026 05:16:46 GMT
USER 1000
# Wed, 02 Dec 2026 05:16:46 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 02 Dec 2026 05:16:46 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.26 org.opencontainers.image.version=8.19.26 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-11-18T21:52:01+00:00 org.opencontainers.image.created=2026-11-18T21:52:01+00:00
# Wed, 02 Dec 2026 05:16:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8a18222f0b6812d00370765efdb38770694bd080820c5a9707e775fbcb14d20`  
		Last Modified: Wed, 02 Dec 2026 05:17:28 GMT  
		Size: 54.0 MB (54003061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7edcf864e6286c5b9671a7a1b77153afbc1de5b24c4a341c417d46b1aa433c1f`  
		Last Modified: Wed, 02 Dec 2026 05:17:25 GMT  
		Size: 1.2 KB (1224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:584660251afdd19fb4092e76f136570380c7bf9a0db69802c326af8e5b3ac80c`  
		Last Modified: Wed, 02 Dec 2026 05:17:36 GMT  
		Size: 449.3 MB (449293133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:effa02ea6057c8f2a6c9725acc4f021acead2877f40a1f2c9003a1d5086733c1`  
		Last Modified: Wed, 02 Dec 2026 05:17:25 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:071eb798dfffc77bfb4afc0d1a8e27b77023b6e8a4b2333f96d1ee1326b0ad4a`  
		Last Modified: Wed, 02 Dec 2026 05:17:26 GMT  
		Size: 1.6 KB (1576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:894b8b61bd50821ab2b0f3bc05c22b27cfb168d36e66a4ca8780c2d148acc881`  
		Last Modified: Wed, 02 Dec 2026 05:17:26 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:151cfb55978eb24cdfbeee5448612453c187a14e2378771005c8f354a00c1341`  
		Last Modified: Wed, 02 Dec 2026 05:17:28 GMT  
		Size: 1.8 KB (1762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e5e1dbcb29fc771f6e0957c5df2c16eceb2a0680dd9b7112b6067a25589890b`  
		Last Modified: Wed, 02 Dec 2026 05:17:28 GMT  
		Size: 6.3 KB (6291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29a05896fc80c91bb24507ca24bcce78490abf030d88dd70b485c091f6bc2be0`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:795bf4f6648f06b1101745f1da57027fb7db8a6ba3f6e295be4e361a879140b3`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 350.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e61bf0378639e83669b48db82d9a1ea1a4f34b0303f7190860fa2882108c21bd`  
		Last Modified: Wed, 02 Dec 2026 05:17:30 GMT  
		Size: 708.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.26` - unknown; unknown

```console
$ docker pull logstash@sha256:fe9d250dd675ed0b13747b3efe1b4525d65b9f0627c5681469909361fa332d6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3634504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68cb7a72b0556e0bc260bacf97b30b6b202fba5a71a5c01c7ac0ea900c6cf91d`

```dockerfile
```

-	Layers:
	-	`sha256:bb9ff518ffe65f9ee37db9ff564883d5e71195605199adbbda92d973fd5d8a34`  
		Last Modified: Wed, 02 Dec 2026 05:17:25 GMT  
		Size: 3.6 MB (3598527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a145d30ec69e103ec590c8ea3371ed13a5e46a90082717dc9c0996cafa43a37`  
		Last Modified: Wed, 02 Dec 2026 05:17:25 GMT  
		Size: 36.0 KB (35977 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.4.10`

```console
$ docker pull logstash@sha256:68eca484a005aeb201f6fa2ddb23fa8e2d1f8ec2d5465be91869412257091d0a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.4.10` - linux; amd64

```console
$ docker pull logstash@sha256:5a1b7626f031cf6eaf45484dd641b683346c4c10b6ed13da4ba294e22bf2ae7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **524.0 MB (523976986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86eaa87113b730e825a223fefd6439b886bb649e06e418015b160bf1c52201b0`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:58:14 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:58:14 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:58:14 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 19:58:14 GMT
WORKDIR /usr/share
# Wed, 02 Dec 2026 19:58:20 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.4.10-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.4.10 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:59:14 GMT
WORKDIR /usr/share/logstash
# Wed, 02 Dec 2026 19:59:14 GMT
USER 1000
# Wed, 02 Dec 2026 19:59:14 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 02 Dec 2026 19:59:14 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:38+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-18T21:48:38+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Wed, 02 Dec 2026 19:59:14 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3bd74cec64ec1a78f9bfe2d8dc43397a8f3e2173a16d4641f58b77a8124279`  
		Last Modified: Wed, 02 Dec 2026 19:59:50 GMT  
		Size: 4.8 MB (4756252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1064bef5b71d5a6d0e51e47054c2f6d8088dcb70bb74cd81a6038e2cbcb81b`  
		Last Modified: Wed, 02 Dec 2026 19:59:59 GMT  
		Size: 478.3 MB (478294125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e861c03d1b52f97158f35a10415b631218cb3bf4e89b74c88992f77dafc3274`  
		Last Modified: Wed, 02 Dec 2026 19:59:50 GMT  
		Size: 6.4 KB (6369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d649fdf9242e6cc037feb3638a815f842396eb6457d21cb6d62c33d508296ed0`  
		Last Modified: Wed, 02 Dec 2026 19:59:50 GMT  
		Size: 255.2 KB (255187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce67d82c99d327be5ce095c716a7e93065032dc674bccc7c865abec45474f46`  
		Last Modified: Wed, 02 Dec 2026 19:59:51 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e77bfca53067f8b1f49948ffec065c1e302d0396be3e8cd3ec4c1cc0d807d5`  
		Last Modified: Wed, 02 Dec 2026 19:59:52 GMT  
		Size: 1.6 KB (1576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1036b75f4c894877585936c7278a0f508e2493a962ac41bb01405457459570b`  
		Last Modified: Wed, 02 Dec 2026 19:59:52 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79a1423e746706ddd3f78091117a0ed70d44658b47cabea254957e6026c860b4`  
		Last Modified: Wed, 02 Dec 2026 19:59:53 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c7f0a9425a623d9ef158bea1b60a7c92291821e558540c33a347671d9bce773`  
		Last Modified: Wed, 02 Dec 2026 19:59:53 GMT  
		Size: 713.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.4.10` - unknown; unknown

```console
$ docker pull logstash@sha256:b47355fe0eae91f543e7fc9d2f9d6843aeb35196280fcbfe330460701dde77d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2117876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63c10560e920a6fe02521e8c199cac5cf10d799f095c814d94ffa0f7689cf82b`

```dockerfile
```

-	Layers:
	-	`sha256:1cc0609bf10ec091a4a02a15c89e0852d45a29b71e59396e70983ac15cad8fa8`  
		Last Modified: Wed, 02 Dec 2026 19:59:50 GMT  
		Size: 2.1 MB (2087664 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e444f179eda3700e7b5fca4231de3113a45ec53b37491eb023fadec18bc20246`  
		Last Modified: Wed, 02 Dec 2026 19:59:50 GMT  
		Size: 30.2 KB (30212 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.4.10` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:6a475a5ac2a6e9bff61c0c5d93a578cd51108bf0767f6e3379bfb82911003971
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **520.3 MB (520334957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:379d4db0ba43071ac907c08f5056c8bb348f1129dde2af9a4548ed13152e1fbd`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:56:06 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:56:06 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:56:06 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 19:56:06 GMT
WORKDIR /usr/share
# Wed, 02 Dec 2026 19:56:12 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.4.10-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.4.10 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:57:09 GMT
WORKDIR /usr/share/logstash
# Wed, 02 Dec 2026 19:57:09 GMT
USER 1000
# Wed, 02 Dec 2026 19:57:09 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 02 Dec 2026 19:57:09 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:38+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-18T21:48:38+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Wed, 02 Dec 2026 19:57:09 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16896c25b327679e554fe3b237f4259de4a90636c243f72f9d70daaa83a3a1cd`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 4.8 MB (4752092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:469996d19793b46020bed2d27230f75fa8513f09b889b388ab81edab33aaf736`  
		Last Modified: Wed, 02 Dec 2026 19:57:56 GMT  
		Size: 476.6 MB (476575228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a02918af7c0e3197fd8765f5000392a3338384f2a010db110ffae33352027b1`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 6.4 KB (6369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936489ffdc813cddd8757a7391dd548d374dd1a1537923c16d5ff16bcb56efdc`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 255.2 KB (255187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f81aea634e077ff54286c795d188cd5dac82a75b061474dae20ffef30e20a8d4`  
		Last Modified: Wed, 02 Dec 2026 19:57:49 GMT  
		Size: 355.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a8920944681145e60b0fd1bda0f64798f34989b87a9ccf59fdeb5eca779c8c`  
		Last Modified: Wed, 02 Dec 2026 19:57:49 GMT  
		Size: 1.6 KB (1579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e5b2bfd7718d3cce41a33a4cb533ac85b764d83b3b7a42e3e95314d9615b008`  
		Last Modified: Wed, 02 Dec 2026 19:57:49 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba6698c01ed33befcfa2208463c305fed89a56d387c314c745f2ac82cbee600`  
		Last Modified: Wed, 02 Dec 2026 19:57:50 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0f6398c7b9484cdee1ab99d0bb29d982478c1cd3ce65a245fa92799bf4908a`  
		Last Modified: Wed, 02 Dec 2026 19:57:50 GMT  
		Size: 713.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.4.10` - unknown; unknown

```console
$ docker pull logstash@sha256:c1aef4667e20109f090b0c50cbdcdc4dd6e0ff359afde7f89f076e42104e3268
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2116741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48429708e29d27072e73dffe56e9c88e24c0b47f2233548f991e9f0479095d1d`

```dockerfile
```

-	Layers:
	-	`sha256:35ca77c6ea94292fc5c6d332eb6d3f0140161da7bbece882e575f34b80eb605b`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 2.1 MB (2086452 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2440a273272f85c1e9e7d009a467d343cdaf3c5e0daf168f55447efafd413360`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 30.3 KB (30289 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.5.7`

```console
$ docker pull logstash@sha256:22bf21f31715e0fe0830805c9fea1ac12bd535634f1197f8bf977804278bd8f2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.7` - linux; amd64

```console
$ docker pull logstash@sha256:03e8889ea32d322fcbbcadd61c7f6a1ff1095787811d326811de6c93734908ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.7 MB (532709680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3ffbd86f693bdd39bf7d63d2ce1618a06dacd65c6093933e6ef20c737262a47`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:58:14 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:58:14 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:58:14 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 19:58:14 GMT
WORKDIR /usr/share
# Wed, 02 Dec 2026 19:58:20 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:58:43 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.7-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.7 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 02 Dec 2026 19:58:43 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 02 Dec 2026 19:58:43 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 02 Dec 2026 19:58:44 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 02 Dec 2026 19:58:44 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Wed, 02 Dec 2026 19:58:44 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Wed, 02 Dec 2026 19:58:44 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Wed, 02 Dec 2026 19:58:44 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:58:44 GMT
WORKDIR /usr/share/logstash
# Wed, 02 Dec 2026 19:58:44 GMT
USER 1000
# Wed, 02 Dec 2026 19:58:44 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 02 Dec 2026 19:58:44 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T21:48:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Wed, 02 Dec 2026 19:58:44 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ea05399c5ca2b86a556e75e4b45bf4c60bfe3e4f6d4a4ad00bf983c37bf8341`  
		Last Modified: Wed, 02 Dec 2026 19:59:22 GMT  
		Size: 4.8 MB (4756260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6c6d5a8d6306d4053aa708f40a4c23e5f082cbaf04d5badd613ec3a52e42837`  
		Last Modified: Wed, 02 Dec 2026 19:59:31 GMT  
		Size: 487.0 MB (487026647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc65508e34819dc7665aaafe6b4d0484b9eb3d0123967e02bdc43841570f6638`  
		Last Modified: Wed, 02 Dec 2026 19:59:22 GMT  
		Size: 6.5 KB (6538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3136986bc3473691ba5a8242bece3c0079cb357471f53053b5d45e8091984ee9`  
		Last Modified: Wed, 02 Dec 2026 19:59:22 GMT  
		Size: 255.2 KB (255180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df35955a467dfcec9e0603b9c3f19c9398a9d9824c1a3b8b3bee534319aa19d8`  
		Last Modified: Wed, 02 Dec 2026 19:59:24 GMT  
		Size: 352.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b330c0cecdb657862f593546e066bf0bb424aec056a294b9123e44df7789d53a`  
		Last Modified: Wed, 02 Dec 2026 19:59:24 GMT  
		Size: 1.6 KB (1580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a4398a08f9cd25d44c56f0232288d946871f2ebbf5d8da629a5c6ed78ec0477`  
		Last Modified: Wed, 02 Dec 2026 19:59:24 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eeeb89836e19e6b693bb8b5be37285ae5b13e8a7fcaa19a85593f91317ea0586`  
		Last Modified: Wed, 02 Dec 2026 19:59:25 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fba0d7c3d95ac62802c19f1fe964ed5cb451655158d63c64ef1ebcdbda7dc39`  
		Last Modified: Wed, 02 Dec 2026 19:59:25 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.7` - unknown; unknown

```console
$ docker pull logstash@sha256:d341f66098c55478ada429c96ea52a34cabc1e582508e7ef2c86b52b00d8efe4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a69c61b8c2ad7898378f2d1960e06ced33fd13b6ab963ff07b7488fe752cac9`

```dockerfile
```

-	Layers:
	-	`sha256:6b47846d3d932d14acf48412633ef0115c83b29c08e664b5d4aeedd6290ce99c`  
		Last Modified: Wed, 02 Dec 2026 19:59:22 GMT  
		Size: 2.1 MB (2112757 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b6fd4af8ea1bd040d63e9eea2571e2efd40576f3c92c899224d40eca80e69afb`  
		Last Modified: Wed, 02 Dec 2026 19:59:22 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.7` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:e9e8202a5ed334e1161bfcf106e64b3c597a5eaf2c7789be5429ab8fbde46c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **529.1 MB (529067676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ecb8c63892df1d507d2d8bcb99136c899725e339e62351ee6e749b1022c81d0`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:56:08 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:56:08 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:56:08 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 19:56:08 GMT
WORKDIR /usr/share
# Wed, 02 Dec 2026 19:56:14 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.7-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.7 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:57:07 GMT
WORKDIR /usr/share/logstash
# Wed, 02 Dec 2026 19:57:07 GMT
USER 1000
# Wed, 02 Dec 2026 19:57:07 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 02 Dec 2026 19:57:07 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T21:48:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Wed, 02 Dec 2026 19:57:07 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7af30be28d6e4e48237e74ec92b4ed05b24fbe5b06b8a715f4d4e62f2136164`  
		Last Modified: Wed, 02 Dec 2026 19:57:47 GMT  
		Size: 4.8 MB (4752100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dcbb8f2aeba71d48dec0cd1a41169d41c5618d26f3ce411caccc7ec64c26ec0`  
		Last Modified: Wed, 02 Dec 2026 19:57:55 GMT  
		Size: 485.3 MB (485307774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:058420b9357d8cf91cc134bc2b0492950e0849e78e45de0f22fb5cf478980bf3`  
		Last Modified: Wed, 02 Dec 2026 19:57:47 GMT  
		Size: 6.5 KB (6542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:085cfe63a05b436659a66b7c7cbdddc1d55c353d745b07739f648df4023d59e0`  
		Last Modified: Wed, 02 Dec 2026 19:57:47 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c124fca051e959bd33626632ce2e22f87f49deede8b289f9fe0bcba78e9a938a`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5db7faeed21ac51127f08b2542522352452f3a71ad952a95ae7d5c89ce960d8`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 1.6 KB (1577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:067871f1d5b1576edf7bffaa112ef331f8db214cd049926bbfe82586813e3393`  
		Last Modified: Wed, 02 Dec 2026 19:57:48 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2c321c964e8f5883fb7d2835117cb5d94712217a0a7597b54cdfdd0aeabd24a`  
		Last Modified: Wed, 02 Dec 2026 19:57:49 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b696b6806467f18f2190418c8500244351b71059ad39f8944c1652dca8b55a`  
		Last Modified: Wed, 02 Dec 2026 19:57:49 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.7` - unknown; unknown

```console
$ docker pull logstash@sha256:6b63e989535062fa91e1867e76915d312d62983cae779e5d6f3cb8081dbbced5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2141822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3e38df9db5e36e5d88abdf638b97aeec22f7ab1d5c3a7d6a07d05601b3924ec`

```dockerfile
```

-	Layers:
	-	`sha256:7600d1c57d834fdc48ade5dff024067f3ce693cbd0a7be3756a9aff8a715728b`  
		Last Modified: Wed, 02 Dec 2026 19:57:47 GMT  
		Size: 2.1 MB (2111545 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9896109ab0ecab82b113aa5faa7fc041eff95d866171d3194cc187acb58755e1`  
		Last Modified: Wed, 02 Dec 2026 19:57:46 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json
