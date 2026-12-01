<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `logstash`

-	[`logstash:8.19.26`](#logstash81926)
-	[`logstash:9.4.10`](#logstash9410)
-	[`logstash:9.5.7`](#logstash957)

## `logstash:8.19.26`

```console
$ docker pull logstash@sha256:5f80ddd17655b7c9e184729b1850acbf99aec1ee4292563631b42ab261dea193
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:8.19.26` - linux; amd64

```console
$ docker pull logstash@sha256:e6256e938108633af74c3af91fab74fb916a1bb89a206b0c6007fd8f694478a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **536.8 MB (536790714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8956385166d678b33276c61f0d1b2c2b4d7289ae5fe2aa5903ba0682f9437f7f`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 10 Nov 2026 18:35:15 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:35:15 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:35:15 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:35:17 GMT
ADD file:54dafd97985c3ec227e2c96be9290657cf2ab456885b5fc8a24c9278bca65e60 in / 
# Tue, 10 Nov 2026 18:35:18 GMT
CMD ["/bin/bash"]
# Wed, 25 Nov 2026 23:46:24 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Wed, 25 Nov 2026 23:46:24 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.26-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.26 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
WORKDIR /usr/share/logstash
# Wed, 25 Nov 2026 23:46:56 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 25 Nov 2026 23:46:56 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 25 Nov 2026 23:46:56 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Wed, 25 Nov 2026 23:46:56 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Wed, 25 Nov 2026 23:46:56 GMT
USER 1000
# Wed, 25 Nov 2026 23:46:56 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 25 Nov 2026 23:46:56 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.26 org.opencontainers.image.version=8.19.26 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-11-18T21:52:01+00:00 org.opencontainers.image.created=2026-11-18T21:52:01+00:00
# Wed, 25 Nov 2026 23:46:56 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ad89ddd1c9e87424e15397776e3bb3eb2dec9c94f65b483dc8126139391ba0`  
		Last Modified: Wed, 25 Nov 2026 23:47:37 GMT  
		Size: 55.7 MB (55732022 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de8ac2a08708a7efcfe3f659ed4901c14e915537db138c8dde147c9ce61e2658`  
		Last Modified: Wed, 25 Nov 2026 23:47:34 GMT  
		Size: 1.2 KB (1224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c98aa4d74413e391b4682204640460bc935e7205b7954ae38f6d204f09691a6c`  
		Last Modified: Wed, 25 Nov 2026 23:47:46 GMT  
		Size: 451.0 MB (450997643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d8ba92613deae9f7eb9c11e22fb485a65b9fd4171b0b7789422bf054eb4932`  
		Last Modified: Wed, 25 Nov 2026 23:47:34 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268667a351220dadeb265a25f13992a2826689e418124b9f6834d71245ecd22b`  
		Last Modified: Wed, 25 Nov 2026 23:47:35 GMT  
		Size: 1.6 KB (1583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df50eaea811df5dfbe5d80f5936bb54c869e987d8a1ce49d920de9b8dab3e72e`  
		Last Modified: Wed, 25 Nov 2026 23:47:36 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac5eee488f7c592a31bba3302831f91d03a8d14380ad5656b4a958c20d8f420d`  
		Last Modified: Wed, 25 Nov 2026 23:47:37 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40c59d152ce610e545100cd117f7b88e78af2c65ca82b0cf564f4ed622a3dcf0`  
		Last Modified: Wed, 25 Nov 2026 23:47:37 GMT  
		Size: 6.3 KB (6298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d75deef5f39cb6f9aaf1ff5d04a37028bdb555734f185412f7b230cde63128ee`  
		Last Modified: Wed, 25 Nov 2026 23:47:38 GMT  
		Size: 255.2 KB (255187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e27150c29e469e1f6f21040ca09a1c9ae9770d4194563ec9abf0796630ba6ee`  
		Last Modified: Wed, 25 Nov 2026 23:47:38 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8958eb5755b94fea6bc279ae2d6c26d229da3b8ce4a814d04b6b46236e8c0e51`  
		Last Modified: Wed, 25 Nov 2026 23:47:38 GMT  
		Size: 715.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.26` - unknown; unknown

```console
$ docker pull logstash@sha256:62755d8508489d5917d03b99fdf9ee54c5ef9bc6f9540c3b50931098f9a92c23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3639108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bc2aebd174e0f796cf2fbaa5941a063d7395fd4a83f533bca7aef75c2cf195e`

```dockerfile
```

-	Layers:
	-	`sha256:8ce1191f3d7f12638bce6c36ed0b9f4e5505c3650d49ad46d0d7be8d21e4e20a`  
		Last Modified: Wed, 25 Nov 2026 23:47:35 GMT  
		Size: 3.6 MB (3603259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69f2a1c211e0f4d340408240784dbf9bcae8e8d5dc72fc69ac66f5a89d72dd22`  
		Last Modified: Wed, 25 Nov 2026 23:47:34 GMT  
		Size: 35.8 KB (35849 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:8.19.26` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:5fa0a15b4338bc74717a1e48a927119734b68bf2bab62a35d9dbbffe18c0fd67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **536.5 MB (536533928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f63b974e53efe1bffd85cb6f1c42d05b2020cfdfc09bbe8244f07f4c630ac5d`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 10 Nov 2026 18:31:19 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:31:19 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:31:19 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:31:22 GMT
ADD file:2a6d7d3511af5b48de2ccdad66ef2aa7544bf264ce928935ad4469c76a66169b in / 
# Tue, 10 Nov 2026 18:31:22 GMT
CMD ["/bin/bash"]
# Wed, 25 Nov 2026 23:46:08 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Wed, 25 Nov 2026 23:46:09 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Wed, 25 Nov 2026 23:46:29 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.26-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.26 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
WORKDIR /usr/share/logstash
# Wed, 25 Nov 2026 23:46:30 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 25 Nov 2026 23:46:30 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 25 Nov 2026 23:46:30 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Wed, 25 Nov 2026 23:46:30 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Wed, 25 Nov 2026 23:46:30 GMT
USER 1000
# Wed, 25 Nov 2026 23:46:30 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 25 Nov 2026 23:46:30 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.26 org.opencontainers.image.version=8.19.26 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-11-18T21:52:01+00:00 org.opencontainers.image.created=2026-11-18T21:52:01+00:00
# Wed, 25 Nov 2026 23:46:30 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:6542099f24f28e8effaa18375a01b636d7898b6807da55b7c2d7a7a8d9eb103c`  
		Last Modified: Tue, 10 Nov 2026 20:09:25 GMT  
		Size: 29.0 MB (28965318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb45895f67f6fd25c8faaa7bbd2aab6b0b03ce056816ef8e3dc6350265f7127`  
		Last Modified: Wed, 25 Nov 2026 23:47:11 GMT  
		Size: 58.0 MB (58007774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3953a78a5c4e133596632d6ad9873ea90672243e230f9902fb7b6118fe8de518`  
		Last Modified: Wed, 25 Nov 2026 23:47:09 GMT  
		Size: 1.2 KB (1227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dd1f0712b761c55f595af2777296ab6b1a9294a0eada4667dfc909c4c5c2ae4`  
		Last Modified: Wed, 25 Nov 2026 23:47:17 GMT  
		Size: 449.3 MB (449293090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0585054e08a69be4f8478eb5dbfcddece819f5bc47fcae4b5ee8f7b1cd0b57`  
		Last Modified: Wed, 25 Nov 2026 23:47:09 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fef6d56558c8849ce957ed2b936a822d34f97b506037c72423395b20c929bb10`  
		Last Modified: Wed, 25 Nov 2026 23:47:10 GMT  
		Size: 1.6 KB (1584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a685116ef6a8c65e500dab0aa7ee423b0ff2a95f445537003173fcc492a2d12c`  
		Last Modified: Wed, 25 Nov 2026 23:47:10 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea59994fdddf8bad58ac04399f514e2ea5cab3c89346915c8d3e06aafc9b967`  
		Last Modified: Wed, 25 Nov 2026 23:47:11 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bab1b7ff49df47298e7ce5c757367516b534b1223ac7fa2d67efe76308c7da73`  
		Last Modified: Wed, 25 Nov 2026 23:47:11 GMT  
		Size: 6.3 KB (6295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5729d7cd9246f0ede0d657bea7c23386b3da96cd0afb10fd51b779e45147b8fc`  
		Last Modified: Wed, 25 Nov 2026 23:47:12 GMT  
		Size: 255.2 KB (255182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:308cad0910abc81dde0fa1e8ca84698fa3e6cff6dd72973f75b0c1ce6eaa6640`  
		Last Modified: Wed, 25 Nov 2026 23:47:12 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d5db5c8f49d7ac08d5ef4b323aeb7237c4187947bd5b6645d75ea178add55a8`  
		Last Modified: Wed, 25 Nov 2026 23:47:13 GMT  
		Size: 713.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.26` - unknown; unknown

```console
$ docker pull logstash@sha256:a1c8130a961e2fb23cae3b1a5fa369a9b2e9597b770774b06f8b70b1bbc3d606
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3639659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d3414aefab7596d0d0f6c4a0ad707ac192eb66cef7e10dd276e43d94b7980a8`

```dockerfile
```

-	Layers:
	-	`sha256:4e18fd2bbd30b0d6a9050846a53b8c52af332f8b2b83b85c21f71e005597c9ce`  
		Last Modified: Wed, 25 Nov 2026 23:47:09 GMT  
		Size: 3.6 MB (3603684 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:863db2b8cf014a12e84ee366334cec6e7c845b6dc9d8decd728f5b4ce6a7ef50`  
		Last Modified: Wed, 25 Nov 2026 23:47:09 GMT  
		Size: 36.0 KB (35975 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.4.10`

```console
$ docker pull logstash@sha256:31a6dcbac206b7f0df00f9d3a33922bf490edd207c8c6aba9f8b1351cf18a940
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.4.10` - linux; amd64

```console
$ docker pull logstash@sha256:17ceae592b7e8d4b43f0fc7f971acf85bfee511c36692fae82f0f0ff960aaa97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **524.0 MB (523980783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb8ca18aefb13877b6e4a462bc603cca5547e25642451a6b60c05f58e288a7d6`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:42:14 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:42:14 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:42:14 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 18:42:14 GMT
WORKDIR /usr/share
# Tue, 01 Dec 2026 18:42:20 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.4.10-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.4.10 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
WORKDIR /usr/share/logstash
# Tue, 01 Dec 2026 18:42:46 GMT
USER 1000
# Tue, 01 Dec 2026 18:42:46 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Tue, 01 Dec 2026 18:42:46 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:38+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-18T21:48:38+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Tue, 01 Dec 2026 18:42:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df8aad17073e9d832052c57167ca419724d88fb2948b15f4fbf77f7aff2f56cf`  
		Last Modified: Tue, 01 Dec 2026 18:43:20 GMT  
		Size: 4.8 MB (4757038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c578a32a0a44da6590c2e684d9e9c3da91dd9a3fbcc26706a2e9e0177a4933d6`  
		Last Modified: Tue, 01 Dec 2026 18:43:29 GMT  
		Size: 478.3 MB (478294021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e383d990b859632c72f83477617471e83767df654c7b74c2cb498d5ba45f795e`  
		Last Modified: Tue, 01 Dec 2026 18:43:20 GMT  
		Size: 6.4 KB (6366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7e63f914f244d2bfd2c12c4cd835ec1e9a5f72cd2c7b927a317a0af2aaa2bf7`  
		Last Modified: Tue, 01 Dec 2026 18:43:20 GMT  
		Size: 255.2 KB (255182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8eda41df84ff5fd3bb224d248889f1791a3e1bcb8cadc821f7cfee9634534930`  
		Last Modified: Tue, 01 Dec 2026 18:43:21 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:657f41ee15cd6abebc888d46b65b21b9604f9be3df1f872685efe9403e3e00e4`  
		Last Modified: Tue, 01 Dec 2026 18:43:21 GMT  
		Size: 1.6 KB (1575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b25ccc2f12f8f1210bf70f0c449490350ef608e25e0554a11b64ceca686be5e8`  
		Last Modified: Tue, 01 Dec 2026 18:43:21 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f217c14023d768faf1b8e4ac234b80d0b37cd053a82b943994ef1195d924573`  
		Last Modified: Tue, 01 Dec 2026 18:43:22 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfa60be0387968df7ec73990464abbb3b076d1cd035216033dc18723af8b1d2b`  
		Last Modified: Tue, 01 Dec 2026 18:43:22 GMT  
		Size: 710.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.4.10` - unknown; unknown

```console
$ docker pull logstash@sha256:7d6d42490ea859023a10110f6c8f418d583b9ca27133936f11db60f117c181c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2117871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84c6000bdce0e27760d034fee867a2826cc3fa0b26295eb178f722fb56fbb337`

```dockerfile
```

-	Layers:
	-	`sha256:1b517406bf2c4bd70177ec95ea653038fe84f4059de5b7267d6feff8cafb78b6`  
		Last Modified: Tue, 01 Dec 2026 18:43:20 GMT  
		Size: 2.1 MB (2087660 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:410177f7f4831c4845db4c8e58c4d333db8eb67fed0b73e5e27f6f47b837049e`  
		Last Modified: Tue, 01 Dec 2026 18:43:20 GMT  
		Size: 30.2 KB (30211 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.4.10` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:30ae756bd6f6635eff58171f1f16f8350d93dec8fec4a714bbc217315929c820
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **520.3 MB (520285028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7da503d0bcd12c10007c86960cd3e2b3a96b4d7f3c0cedaeac47e33ac98d0f2f`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 05:02:02 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:02:03 GMT
ENV container oci
# Tue, 01 Dec 2026 05:02:04 GMT
COPY dir:7550f7bc2532b914c5a6d11716c73a406849bbcf14db14a4d3aaabccc169a8ce in /      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:02:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:02:06 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:01:33Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:01:33Z" "architecture"="aarch64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:01:33Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:42:02 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:42:02 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:42:02 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 18:42:02 GMT
WORKDIR /usr/share
# Tue, 01 Dec 2026 18:42:08 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.4.10-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.4.10 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:43:06 GMT
WORKDIR /usr/share/logstash
# Tue, 01 Dec 2026 18:43:06 GMT
USER 1000
# Tue, 01 Dec 2026 18:43:06 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Tue, 01 Dec 2026 18:43:06 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:38+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-18T21:48:38+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Tue, 01 Dec 2026 18:43:06 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:382dacb5712b9e99ccdf7c7846cc85999ab9cb60057edb9c73e9f974427c6291`  
		Last Modified: Tue, 01 Dec 2026 18:43:45 GMT  
		Size: 4.8 MB (4750822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43da4667cad96fa7f288074e5671bf51a05f144a41216d0edf8f95a093f2c4be`  
		Last Modified: Tue, 01 Dec 2026 18:43:53 GMT  
		Size: 476.6 MB (476575292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a13edff97d15a818e2454dea8fbe66b3d30dd8aa4d549b0872149cd6eb26e0e`  
		Last Modified: Tue, 01 Dec 2026 18:43:45 GMT  
		Size: 6.4 KB (6364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:165db87dc007b884f74fb7a151d64a89d5e60d8f7908552e6df97a80a907f991`  
		Last Modified: Tue, 01 Dec 2026 18:43:45 GMT  
		Size: 255.2 KB (255180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:839d920726cfe37a2564550521f2a607c21ab5422983073b32441787bb4779a4`  
		Last Modified: Tue, 01 Dec 2026 18:43:46 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c674669a9f5c377ed6b2b0ebb5bf84b8f56450d0639d7389640c7cfac50c5990`  
		Last Modified: Tue, 01 Dec 2026 18:43:46 GMT  
		Size: 1.6 KB (1578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d25143cdc42d4f8685e9499c4912fe135617d0735f7550d81b12f5f49faea27`  
		Last Modified: Tue, 01 Dec 2026 18:43:47 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:063438c56171205d0aef349271f18b680a145026eb7f24a1f3d0272a17067f53`  
		Last Modified: Tue, 01 Dec 2026 18:43:48 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0ce62688e27916e1fa10252189c8868df05f8caaa4d1cc13039a3cd5699400c`  
		Last Modified: Tue, 01 Dec 2026 18:43:48 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.4.10` - unknown; unknown

```console
$ docker pull logstash@sha256:fcb2117327fc77e6eeb8c982bd8c2d75f8a915b39921d8b3884eeeadc64f4753
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2116737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f6fd02e1e7c7caac271ccb5a3d17234d1176d0757d77afe7c97b5724e8b5e0e`

```dockerfile
```

-	Layers:
	-	`sha256:3d6240794dff273c31ba947fecdb7ea418fc39a4f437aeaaa48a8bdff3eea644`  
		Last Modified: Tue, 01 Dec 2026 18:43:45 GMT  
		Size: 2.1 MB (2086448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20f32754a3a8a1c98b10fef3c6d7a424cecf34f366b03143ecea844e1bac0589`  
		Last Modified: Tue, 01 Dec 2026 18:43:45 GMT  
		Size: 30.3 KB (30289 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.5.7`

```console
$ docker pull logstash@sha256:e1c8423df2fad58da76ceaaf1de1adad5b41b2fe553d37f863dff14db1f3b84e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.7` - linux; amd64

```console
$ docker pull logstash@sha256:693a7de11f14152535af18ea39f9b4c3dcbf76a4ab03b06ce7721e7e3e3141ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.7 MB (532714641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21e001d42b1361224f760ba16e50731140b552672bcfdf3d4f7415fdc5c3dd64`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:42:16 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:42:16 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:42:16 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 18:42:16 GMT
WORKDIR /usr/share
# Tue, 01 Dec 2026 18:42:22 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.7-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.7 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:43:20 GMT
WORKDIR /usr/share/logstash
# Tue, 01 Dec 2026 18:43:20 GMT
USER 1000
# Tue, 01 Dec 2026 18:43:20 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Tue, 01 Dec 2026 18:43:20 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T21:48:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Tue, 01 Dec 2026 18:43:20 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4c17b15ccd8eb0fae1f0257603bc6c7ff7b7df82bb7793aef6f9e557be7c470`  
		Last Modified: Tue, 01 Dec 2026 18:43:56 GMT  
		Size: 4.8 MB (4757040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eccf597855e8956124009fa0a9c6c93604ca2eaf15fad4137bd90ac2431d5978`  
		Last Modified: Tue, 01 Dec 2026 18:44:04 GMT  
		Size: 487.0 MB (487027694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb9aadcdc7088cf53a40aa4b6c128051b330668668589ecc5842b76c50e51a0`  
		Last Modified: Tue, 01 Dec 2026 18:43:56 GMT  
		Size: 6.5 KB (6543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffd4fe9cb76b0e22162abae1c0924d057df1b2e76bc98f5a35cdf2974cf4eedc`  
		Last Modified: Tue, 01 Dec 2026 18:43:56 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eaf95e8860ab36e2bb5f38c21594ac220fafa7c10b2937e73a97636c073ff91`  
		Last Modified: Tue, 01 Dec 2026 18:43:57 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ef65e8947f8f24c69fe6bc81fae77975b7572d3a17d05456394b605a516874`  
		Last Modified: Tue, 01 Dec 2026 18:43:57 GMT  
		Size: 1.6 KB (1573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09518f7c354de256c3ff68037f96a2f4512ea9aeefdaa9546d4c6bc19d86265d`  
		Last Modified: Tue, 01 Dec 2026 18:43:57 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee361507d6244cdc3f0fe9c006de35090d7723cf4a88f6c0c9005e39ac7d77d`  
		Last Modified: Tue, 01 Dec 2026 18:43:58 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58c37807d098feb796d24f4719c3aa5cda0e95596b65dd216bf544d2325f30d8`  
		Last Modified: Tue, 01 Dec 2026 18:43:58 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.7` - unknown; unknown

```console
$ docker pull logstash@sha256:c32e50c84a38c19c86c5087e1dce432ff72944a19fc7d9303ef8137c063a84b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142953 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cf3230dd052be41de2bdb143ad8292775640d1b0a594f12dfec9ad309b4eff9`

```dockerfile
```

-	Layers:
	-	`sha256:85a16e4558758844ad4e2f19df2c6e2b56b57ae76b1306f6a3b20f526c6364d0`  
		Last Modified: Tue, 01 Dec 2026 18:43:56 GMT  
		Size: 2.1 MB (2112753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14595bebb9cef848095304e9e1119e738aacbaf588f56115e6562a5c99fab710`  
		Last Modified: Tue, 01 Dec 2026 18:43:55 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.7` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:c3c5b085b828a4e0ff7081333de0bd888e9905d833d3156524a6cdca648cf4bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **529.0 MB (529017554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8d5a264ab1e038bb15d9e912568be7367149998a35fa79ce498344caa4110ee`
-	Entrypoint: `["\/usr\/local\/bin\/docker-entrypoint"]`

```dockerfile
# Tue, 01 Dec 2026 05:02:02 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:02:03 GMT
ENV container oci
# Tue, 01 Dec 2026 05:02:04 GMT
COPY dir:7550f7bc2532b914c5a6d11716c73a406849bbcf14db14a4d3aaabccc169a8ce in /      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:02:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:02:06 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:01:33Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:01:33Z" "architecture"="aarch64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:01:33Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:42:03 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:42:03 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:42:03 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 18:42:03 GMT
WORKDIR /usr/share
# Tue, 01 Dec 2026 18:42:08 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:43:10 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.7-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.7 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Tue, 01 Dec 2026 18:43:10 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Tue, 01 Dec 2026 18:43:10 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Tue, 01 Dec 2026 18:43:10 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Tue, 01 Dec 2026 18:43:10 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Tue, 01 Dec 2026 18:43:10 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Tue, 01 Dec 2026 18:43:11 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Tue, 01 Dec 2026 18:43:11 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:43:11 GMT
WORKDIR /usr/share/logstash
# Tue, 01 Dec 2026 18:43:11 GMT
USER 1000
# Tue, 01 Dec 2026 18:43:11 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Tue, 01 Dec 2026 18:43:11 GMT
LABEL org.label-schema.build-date=2026-11-18T21:48:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T21:48:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Tue, 01 Dec 2026 18:43:11 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:456d14d9ea5aed33195ce866567c46e824ffda84b3a37e3cc31af71a7492b4bc`  
		Last Modified: Tue, 01 Dec 2026 18:43:51 GMT  
		Size: 4.8 MB (4750853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dff10dd6aa129125952a554113694a25f7586a2f3e6560eabb5a7178b8f7edf7`  
		Last Modified: Tue, 01 Dec 2026 18:44:01 GMT  
		Size: 485.3 MB (485307617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1aed5e90c45e70fc93aacfa8a165cf427566d13fa949d413d8fc430c00af7d38`  
		Last Modified: Tue, 01 Dec 2026 18:43:51 GMT  
		Size: 6.5 KB (6537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb624f0687da43f618e008105fbebf2b4cf25b10b3aa5f0aaed570c52f5c783`  
		Last Modified: Tue, 01 Dec 2026 18:43:51 GMT  
		Size: 255.2 KB (255184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3cbe82c90e108d5005b57dc6cd2c596eb7c6921c571cf7723ee8f9b9a5d8f4`  
		Last Modified: Tue, 01 Dec 2026 18:43:52 GMT  
		Size: 355.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d0de036009ea40a0a3b561f5ca91b66779897f4a25bdfe9394b0f1f10babd7`  
		Last Modified: Tue, 01 Dec 2026 18:43:52 GMT  
		Size: 1.6 KB (1574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:024963e69af409b8a23315b2bfe6fe7bea891132d525112b661924d2df94da95`  
		Last Modified: Tue, 01 Dec 2026 18:43:52 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bf9662626a4fd358707850a9a132d93deab99a1b0831b148348f3cfaf22d1dd`  
		Last Modified: Tue, 01 Dec 2026 18:43:54 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36b25c372e8e90e7d0881c410571221431771566f4fc891878a45eedf19a32c1`  
		Last Modified: Tue, 01 Dec 2026 18:43:54 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.7` - unknown; unknown

```console
$ docker pull logstash@sha256:dd2c7cdb68ccdc0cf3444713259e633dd9cf9b7fbbed87cb24575d2d52906c99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2141818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61abc63758df2042acdb201a02c206d6709280f4967a7b0f5cadb74127c06d77`

```dockerfile
```

-	Layers:
	-	`sha256:269bafb753412c67cf141c6555478304dc2d074bec693711cf7610f1cc67da98`  
		Last Modified: Tue, 01 Dec 2026 18:43:51 GMT  
		Size: 2.1 MB (2111541 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45c35ad43e5c6c22f00caa5c4d490410eb67104b3fc527130a457ea76bafe9f2`  
		Last Modified: Tue, 01 Dec 2026 18:43:51 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json
