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
$ docker pull logstash@sha256:6addc43b9da74c11331337e2539e877f8f96c1d888f25f4af94cee84b52dc5bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.4.10` - linux; amd64

```console
$ docker pull logstash@sha256:97f97f93fc9c2cb82556dcc31d3e30243e2c675efd025ffdee749015ec8067d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **524.0 MB (523953732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87191642976d8178e3cf681b48dd3aa942e9b9881a022b94140c0d3d61fc33f0`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:33 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:30:33 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:30:33 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 11 Dec 2026 00:30:33 GMT
WORKDIR /usr/share
# Fri, 11 Dec 2026 00:30:39 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.4.10-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.4.10 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:31:29 GMT
WORKDIR /usr/share/logstash
# Fri, 11 Dec 2026 00:31:29 GMT
USER 1000
# Fri, 11 Dec 2026 00:31:29 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 11 Dec 2026 00:31:29 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:38+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-18T21:48:38+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 11 Dec 2026 00:31:29 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e6682cc998a42955c1407897c1a7fa6b5c3c1aafc4a15f8754dddba4484fe0`  
		Last Modified: Fri, 11 Dec 2026 00:32:03 GMT  
		Size: 4.8 MB (4760608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cf9019173e2ab364de0a172be459ad4e5e4da801667d2bebe11a7b0658c5b`  
		Last Modified: Fri, 11 Dec 2026 00:32:14 GMT  
		Size: 478.3 MB (478294892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9db2fa195965ee3ee3aed70eda6e2757fd4a61182f603611d495cd62c3fe7a4`  
		Last Modified: Fri, 11 Dec 2026 00:32:03 GMT  
		Size: 6.4 KB (6365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb2e053c6a7bf1331f1ce0bb8da781bc3852cd4ce5693b1afebfb945eccc7bd2`  
		Last Modified: Fri, 11 Dec 2026 00:32:03 GMT  
		Size: 255.2 KB (255183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b52bb9e65eb61eab3a847a76427d05d80de974df6686636c0959b0fe333ac8a`  
		Last Modified: Fri, 11 Dec 2026 00:32:04 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:082644760375dc514571a4450997876ef068bebdd3ff54e07c26b2bae06c2351`  
		Last Modified: Fri, 11 Dec 2026 00:32:05 GMT  
		Size: 1.6 KB (1575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdaaf5b50dc6f52eada21b977a0d6946dc1c6f408fecbad3c6c391ffbee087ea`  
		Last Modified: Fri, 11 Dec 2026 00:32:05 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82abf310ff99614632b5200f154148c188039927a027bd7b9e4d157c589d383`  
		Last Modified: Fri, 11 Dec 2026 00:32:06 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0af727e13598edf2e2ac03f294b8ece40b7eebe2c0806a508cfd02ce8aa38363`  
		Last Modified: Fri, 11 Dec 2026 00:32:06 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.4.10` - unknown; unknown

```console
$ docker pull logstash@sha256:df6036d794399b4950da7e55ccc63d3896b322d1515c5d1e645fb3b26993d542
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2117910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47dfe70ce30bdc6ef82e20428e4dbbad3f9984bff8a545baf5c02ee481ec6a1e`

```dockerfile
```

-	Layers:
	-	`sha256:6550d806a85c676c5b936cf7544bc6d721e4694acf3c904ff0893e27c7646cc9`  
		Last Modified: Fri, 11 Dec 2026 00:32:03 GMT  
		Size: 2.1 MB (2087698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8afede4e5bc83555721c0fb93113ca6c439afd81547ea9c73534303862fe8098`  
		Last Modified: Fri, 11 Dec 2026 00:32:03 GMT  
		Size: 30.2 KB (30212 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.4.10` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:ae7c8aa656235bebe1fd17faef76f430092af4e332d7f2c76889e16f6e765200
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **520.3 MB (520296930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dab2260ea8781132cb7943adb3d75852e5d914d256b7331dd374430fd6534c52`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:29:45 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:29:45 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:45 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 11 Dec 2026 00:29:45 GMT
WORKDIR /usr/share
# Fri, 11 Dec 2026 00:29:51 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.4.10-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.4.10 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
WORKDIR /usr/share/logstash
# Fri, 11 Dec 2026 00:30:45 GMT
USER 1000
# Fri, 11 Dec 2026 00:30:45 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 11 Dec 2026 00:30:45 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:38+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-18T21:48:38+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 11 Dec 2026 00:30:45 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9939e234f12d1bd4ab6154a1eea3fb883bc9f3be93fbadb25e7457bc5509ff6`  
		Last Modified: Fri, 11 Dec 2026 00:31:25 GMT  
		Size: 4.7 MB (4749446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a755b87f04d2b0016ee0cbc05a8d938e6edcf6fcbf7c52ac43a8d73e14f9ea45`  
		Last Modified: Fri, 11 Dec 2026 00:31:33 GMT  
		Size: 476.6 MB (476575002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdde5bd86be1085260b326d2af9ff73bad1c45ca416d7403daaa3ae5f013342`  
		Last Modified: Fri, 11 Dec 2026 00:31:25 GMT  
		Size: 6.4 KB (6364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32f4800fc48ccbe45f00e7bcf0e6b71d0e2fe8a35a6396247aa9bd17cff064ae`  
		Last Modified: Fri, 11 Dec 2026 00:31:25 GMT  
		Size: 255.2 KB (255182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c0d1141509c337a5ab52c684d3894658949c9287c866f42f726e2ba10608742`  
		Last Modified: Fri, 11 Dec 2026 00:31:26 GMT  
		Size: 355.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36c2888c1da36cd38b4b8451c390bb23920145b8959226bfb24ff00dace80d9c`  
		Last Modified: Fri, 11 Dec 2026 00:31:26 GMT  
		Size: 1.6 KB (1576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c580c9ca56c6dcd20e35d8903902b75848e4063c68584395afcce2efdb607f58`  
		Last Modified: Fri, 11 Dec 2026 00:31:26 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:972d0f50f35e17549cec6b9a16377e7a7aa2b3f189070702b99a636512197f8e`  
		Last Modified: Fri, 11 Dec 2026 00:31:27 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f35715144082567b61ee9afc4d72e12404e67ecf65d7c1fb34f4fb3cb965cc85`  
		Last Modified: Fri, 11 Dec 2026 00:31:27 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.4.10` - unknown; unknown

```console
$ docker pull logstash@sha256:81a6c1cc232ae4c9f1519acadf8c24bd630824fe13a1607c89b4c926c26ebd19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2116774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eadfe28a37ebabaef417925a93e4b31acedccfd78ce39d0c53ee755451b2e755`

```dockerfile
```

-	Layers:
	-	`sha256:c0c01345d3e653b03943aef795b51a2e4dc1804b7663bd979a77b7464cf03718`  
		Last Modified: Fri, 11 Dec 2026 00:31:25 GMT  
		Size: 2.1 MB (2086486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a285a5e26d24cf45bae947c8fec5c3157537528a8898160a1de9ef05ac4eb889`  
		Last Modified: Fri, 11 Dec 2026 00:31:25 GMT  
		Size: 30.3 KB (30288 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.5.7`

```console
$ docker pull logstash@sha256:60be486d4cf722a63a5051694ac5e6c81a20f60eb9b7266e525cfbbba48cb0ba
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.7` - linux; amd64

```console
$ docker pull logstash@sha256:7e3a7dfc36f8c5ee370fb149c107138361305a520089108ea26fa72f104da8a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.7 MB (532685717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd32e1fd97621911a4c99b150f253690e35eff2f0c7517a75e7a9287705d49b0`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:43:24 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:43:24 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:43:24 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 11 Dec 2026 00:43:24 GMT
WORKDIR /usr/share
# Fri, 11 Dec 2026 00:43:30 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.7-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.7 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:44:23 GMT
WORKDIR /usr/share/logstash
# Fri, 11 Dec 2026 00:44:23 GMT
USER 1000
# Fri, 11 Dec 2026 00:44:23 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 11 Dec 2026 00:44:23 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T21:48:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 11 Dec 2026 00:44:23 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf22038f7df86019e414e682ebed92822fefd87cafd6ad4e4a03fa2414658be4`  
		Last Modified: Fri, 11 Dec 2026 00:44:59 GMT  
		Size: 4.8 MB (4760577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ac2bb6a1987786884d7d9ca9748545f2b8428731f9e0eae0bbe91909baa6d2`  
		Last Modified: Fri, 11 Dec 2026 00:45:09 GMT  
		Size: 487.0 MB (487026725 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea3ccdc491d97fe82e5676e5897f2a5f424d01a329b6fcced1ea245da06100a0`  
		Last Modified: Fri, 11 Dec 2026 00:44:59 GMT  
		Size: 6.5 KB (6539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:280a0ee712d83daddc2f2de1238a9222ffff72ee25edc0d2b691c74e2ccc5d88`  
		Last Modified: Fri, 11 Dec 2026 00:44:59 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e15554e1c002bec5eb74175739620963528f632956aa0104e3f4041995ba5c`  
		Last Modified: Fri, 11 Dec 2026 00:45:00 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:645a07f5195ef4d3e8300dd8943897ffcc7148ee8f385133e77bf2b81a1eb88a`  
		Last Modified: Fri, 11 Dec 2026 00:45:00 GMT  
		Size: 1.6 KB (1577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e1974d71e7ae3dde210f57563641c89a16be13daf6dccfc660781f744c0e55f`  
		Last Modified: Fri, 11 Dec 2026 00:45:01 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b3f7e53f66e29eb9165595cae60d11909b425c9f8645fe7e35cc7e07d3cdad5`  
		Last Modified: Fri, 11 Dec 2026 00:45:02 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb6d66924c7a9633c45891b8bb5c4ac27b9ae74f64049a9f3da1c9c8aabc2ee0`  
		Last Modified: Fri, 11 Dec 2026 00:45:02 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.7` - unknown; unknown

```console
$ docker pull logstash@sha256:9eae6ff5892177f0f62eda96154b41bade5ee17277d77a98fa3f2dc094cbb2a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ea8ed8bf7e8ac2634e2b6b690380b02f578e52d9efe6956b64908dbf83a1be9`

```dockerfile
```

-	Layers:
	-	`sha256:d267c621403961cc00a4db21d5f9d5223180580fc098033330067971e87f0341`  
		Last Modified: Fri, 11 Dec 2026 00:44:59 GMT  
		Size: 2.1 MB (2112791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddcbf22cb250d86d43611fd3c7fb45e322cf8d979c5310b7c4dd47ba59eac008`  
		Last Modified: Fri, 11 Dec 2026 00:44:59 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.7` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:e44ba31f7b7534d8f8cfab8e0179e0d0f7d8dd9796b530103be9cc595039818b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **529.0 MB (529029554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53b8285d5702b5cdb7f9cf899991b9ba6bcaf9f16fcd1f37f806b10eb29eda3a`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:29:55 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:29:55 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:55 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 11 Dec 2026 00:29:55 GMT
WORKDIR /usr/share
# Fri, 11 Dec 2026 00:30:00 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.7-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.7 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:30:27 GMT
WORKDIR /usr/share/logstash
# Fri, 11 Dec 2026 00:30:27 GMT
USER 1000
# Fri, 11 Dec 2026 00:30:27 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 11 Dec 2026 00:30:27 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T21:48:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 11 Dec 2026 00:30:27 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceb26f8506d4b626521c37a6839ea77b1c68b8bd17190fefc16feb6e30729362`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 4.7 MB (4749436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbae01cb83c734dab40816f7d93ba34056d1924ad341374c08860bb9e87578da`  
		Last Modified: Fri, 11 Dec 2026 00:31:30 GMT  
		Size: 485.3 MB (485307477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97115466a129bc5d7bcc0b9c991a973d5af504f5fe63a7955e7e860c1c7c4e0c`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 6.5 KB (6536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1dd3ae1b41fda61f85455197b15220c92b9d5848ae072a914c44d37d48a5a9`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 255.2 KB (255179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc73d1bd75d1c3af30a9f83c09827feb09431520d06dd92c24d55d878547d393`  
		Last Modified: Fri, 11 Dec 2026 00:31:08 GMT  
		Size: 352.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5456cd106f3bed5dfc09775d1d57ba863540bb44d8ca602a9326bd908ae863f`  
		Last Modified: Fri, 11 Dec 2026 00:31:08 GMT  
		Size: 1.6 KB (1575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2da8c72ee6d258aaaf512e20cccc707e09ec4a6399b1f6b23b0fae316bbb3941`  
		Last Modified: Fri, 11 Dec 2026 00:31:09 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1573d3872012ac1224bac8715c909ea0f127b57a536fb2716fb7cc590931b13`  
		Last Modified: Fri, 11 Dec 2026 00:31:10 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebf97a838e1c13573ede4e3be78ee744aad4cabc7d6bb93dad2c3ace315f862b`  
		Last Modified: Fri, 11 Dec 2026 00:31:10 GMT  
		Size: 710.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.7` - unknown; unknown

```console
$ docker pull logstash@sha256:d77761e8b5df8e2a3bdf30dbfc0a652eccd8506e1ab9a5daaa75ecb3ae431804
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2141855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf7acb9ec8299e7b585494465942e68406940f72634bf2ca984ff709ddfa84e1`

```dockerfile
```

-	Layers:
	-	`sha256:2170ba19e27948bd561d1ab9f05e964ced8adb738f1b6f6790db26219d8d4b77`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 2.1 MB (2111579 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc2a3b8be2487fea3514f54b2d215d580efcfff8f22305b6441c3a1ba8ebde32`  
		Last Modified: Fri, 11 Dec 2026 00:31:06 GMT  
		Size: 30.3 KB (30276 bytes)  
		MIME: application/vnd.in-toto+json
