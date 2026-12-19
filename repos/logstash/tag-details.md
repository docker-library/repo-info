<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `logstash`

-	[`logstash:8.19.26`](#logstash81926)
-	[`logstash:9.5.8`](#logstash958)
-	[`logstash:9.6.0`](#logstash960)

## `logstash:8.19.26`

```console
$ docker pull logstash@sha256:7d9f447193cb23136ee486c11832156423ecbb0d1d325605869156a4e813fe73
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:8.19.26` - linux; amd64

```console
$ docker pull logstash@sha256:f728d82ded4d0bf19d1b624e3b20c7c98dc3e0b9ab93e584774455b404a8428c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **531.2 MB (531160668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a98c19daaf99b1b4e8883bb881858ceb0feb1b05e575285456fe59f7767c17d`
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
# Wed, 16 Dec 2026 02:44:45 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Wed, 16 Dec 2026 02:44:45 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Wed, 16 Dec 2026 02:45:24 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.26-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.26 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 16 Dec 2026 02:45:24 GMT
WORKDIR /usr/share/logstash
# Wed, 16 Dec 2026 02:45:24 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 16 Dec 2026 02:45:24 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:45:24 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Wed, 16 Dec 2026 02:45:24 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Wed, 16 Dec 2026 02:45:24 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Wed, 16 Dec 2026 02:45:24 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Wed, 16 Dec 2026 02:45:24 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:45:24 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 16 Dec 2026 02:45:25 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 16 Dec 2026 02:45:25 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 16 Dec 2026 02:45:25 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:45:25 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Wed, 16 Dec 2026 02:45:25 GMT
USER 1000
# Wed, 16 Dec 2026 02:45:25 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 16 Dec 2026 02:45:25 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.26 org.opencontainers.image.version=8.19.26 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-11-18T21:52:01+00:00 org.opencontainers.image.created=2026-11-18T21:52:01+00:00
# Wed, 16 Dec 2026 02:45:25 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1267ae987cc386e321888d63c80b89782f0b30fc404abfe0efa8e59d4898cc48`  
		Last Modified: Wed, 16 Dec 2026 02:47:06 GMT  
		Size: 50.1 MB (50099565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cfa9f3349dcb5d668a2cd41e03378103590823eeac8df17b6c1fd04b144400d`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 1.2 KB (1223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac71aac5079644343639de23d4d759a21da6659bc4e7521fd75294aa9ddc7415`  
		Last Modified: Wed, 16 Dec 2026 02:47:13 GMT  
		Size: 451.0 MB (450997550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebfab31cf27d82a79213e37c832fe793470e92c2de44b017674ed99cc14b60c8`  
		Last Modified: Wed, 16 Dec 2026 02:47:04 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f796c2dfe941c450d617a3ef7d928e7e1628e11e4171df886939640bdd26b4e`  
		Last Modified: Wed, 16 Dec 2026 02:47:05 GMT  
		Size: 1.6 KB (1578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0ae388322b2ece28b6e34704c2953b22178529aeb205d3e2e0f8dc4c9139277`  
		Last Modified: Wed, 16 Dec 2026 02:47:05 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef9a72c9cf4c18b45f55385157c272913b423ebb4a9f6fd036dbfca472a36bb8`  
		Last Modified: Wed, 16 Dec 2026 02:47:06 GMT  
		Size: 1.8 KB (1763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:397f769bf75cb14a554725a7ce2bde5acae4a464086bdd8fdd0b44465e3659f1`  
		Last Modified: Wed, 16 Dec 2026 02:47:06 GMT  
		Size: 6.3 KB (6297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a04b4b6653cf33dfc0d7a63c495cab6a6ace9951a570e18ccad39c7dd61a61`  
		Last Modified: Wed, 16 Dec 2026 02:47:07 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0192b6e6350a8b27a8edece0f08bf5097e869dbd879ca7d7c6eeccf2dff99b10`  
		Last Modified: Wed, 16 Dec 2026 02:47:07 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25cb7b8adf98c5d73650fc78d36f22a696dc741a5b7db54e771be898c7f7dffa`  
		Last Modified: Wed, 16 Dec 2026 02:47:07 GMT  
		Size: 710.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.26` - unknown; unknown

```console
$ docker pull logstash@sha256:0ce63d1127f7b33351f32519170e99bddd4b7d8836c43d6b2c8f4ffdbd05867d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3793999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e01943f405ad2f93a3f323f500c3c0b233b3eee6ab74a7540b3dc6c3c194859`

```dockerfile
```

-	Layers:
	-	`sha256:9fae2945726c3ce73f52f2bed71eb65e29caf5a08e356fc1a4a083ee59f6341a`  
		Last Modified: Wed, 16 Dec 2026 02:47:04 GMT  
		Size: 3.8 MB (3758150 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4818579033900a020826433b2b128606ba84e1ea1c3c016e1ba946fa9b92b2e`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 35.8 KB (35849 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:8.19.26` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:b68f8b28c175f437b465351ccaf4ab08132cec7f65bfc3f0fc33e55bea305bd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **531.4 MB (531369390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c2676635b6e45dfcfc4731ec4b9fa22d66fc8f988d2b5aa1997c558f8fd09b1`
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
# Wed, 16 Dec 2026 02:46:02 GMT
RUN for iter in {1..10}; do       export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&   apt-get upgrade -y &&   apt-get install -y procps findutils tar gzip &&         apt-get install -y locales &&         apt-get install -y curl &&     apt-get clean all &&       locale-gen 'en_US.UTF-8' &&     apt-get clean metadata &&   exit_code=0 && break || exit_code=$? && echo "packaging error: retry $iter in 10s" && apt-get clean all &&   apt-get clean metadata && sleep 10; done; (exit $exit_code) # buildkit
# Wed, 16 Dec 2026 02:46:02 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 logstash &&   useradd --uid 1000 --gid 1000 --home /usr/share/logstash --no-create-home logstash # buildkit
# Wed, 16 Dec 2026 02:46:41 GMT
RUN curl -Lo - https://artifacts.elastic.co/downloads/logstash/logstash-8.19.26-linux-$(arch).tar.gz |   tar zxf - -C /usr/share &&   mv /usr/share/logstash-8.19.26 /usr/share/logstash &&   chown --recursive logstash:logstash /usr/share/logstash/ &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses/ &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Wed, 16 Dec 2026 02:46:41 GMT
WORKDIR /usr/share/logstash
# Wed, 16 Dec 2026 02:46:41 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 16 Dec 2026 02:46:41 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:46:41 GMT
COPY config/logstash-full.yml config/logstash.yml # buildkit
# Wed, 16 Dec 2026 02:46:41 GMT
COPY config/pipelines.yml config/log4j2.properties config/log4j2.file.properties config/ # buildkit
# Wed, 16 Dec 2026 02:46:41 GMT
COPY pipeline/default.conf pipeline/logstash.conf # buildkit
# Wed, 16 Dec 2026 02:46:41 GMT
RUN chown --recursive logstash:root config/ pipeline/ # buildkit
# Wed, 16 Dec 2026 02:46:41 GMT
ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:46:41 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
COPY bin/docker-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
RUN chmod 0755 /usr/local/bin/docker-entrypoint # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
USER 1000
# Wed, 16 Dec 2026 02:46:42 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Wed, 16 Dec 2026 02:46:42 GMT
LABEL org.label-schema.schema-version=1.0 org.label-schema.vendor=Elastic org.opencontainers.image.vendor=Elastic org.label-schema.name=logstash org.opencontainers.image.title=logstash org.label-schema.version=8.19.26 org.opencontainers.image.version=8.19.26 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.license=Elastic License org.opencontainers.image.licenses=Elastic License org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.label-schema.build-date=2026-11-18T21:52:01+00:00 org.opencontainers.image.created=2026-11-18T21:52:01+00:00
# Wed, 16 Dec 2026 02:46:42 GMT
ENTRYPOINT ["/usr/local/bin/docker-entrypoint"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e06bc229b2923de65a4f207f9890261866a13541344b92723bd853a7bf4946`  
		Last Modified: Wed, 16 Dec 2026 02:48:23 GMT  
		Size: 52.8 MB (52840554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8df77354ea683dcf3462ecef07b247f34d6928eaf3983480a56a21f6a6cd88f`  
		Last Modified: Wed, 16 Dec 2026 02:48:21 GMT  
		Size: 1.2 KB (1222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd3df894860d68c0b9f187749bd63c5c9e91b9ee9bbac907faf34919f723e12a`  
		Last Modified: Wed, 16 Dec 2026 02:48:30 GMT  
		Size: 449.3 MB (449293395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:640d5e71354bdb43dd5ba74093107b913e634248e4ff20161058b07aaf737f11`  
		Last Modified: Wed, 16 Dec 2026 02:48:21 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c769928b678f5b5477241f4be6b9b16a927452e7cc5ac641d0c56797c15ec8d`  
		Last Modified: Wed, 16 Dec 2026 02:48:22 GMT  
		Size: 1.6 KB (1577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e80cfd89d7fbf2a25236b1e68650ebf388f8a5a65ba7e34e6210cf867f74de16`  
		Last Modified: Wed, 16 Dec 2026 02:48:22 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f90752fc3a0bfd086684a6041f60c4d4e31e3b911e729eccf69c79cb4bb1cbd`  
		Last Modified: Wed, 16 Dec 2026 02:48:23 GMT  
		Size: 1.8 KB (1763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a64f28a2cb8d1e31b24553dc08085a09ac1a077e49c610e8d13327bd1155f312`  
		Last Modified: Wed, 16 Dec 2026 02:48:24 GMT  
		Size: 6.3 KB (6294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74f7e38f40f435b68044c9b6f1964f773e1302e95eb0ff28067fe2f02b19e078`  
		Last Modified: Wed, 16 Dec 2026 02:48:25 GMT  
		Size: 255.2 KB (255187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc134795ff9673ef97c598e7936aa8c1c35b5310605c8dcb2db24ae0afc59c1`  
		Last Modified: Wed, 16 Dec 2026 02:48:25 GMT  
		Size: 353.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c02ddae1911a7c76685f65ec35175f3f22c7cedf7567f2bd12396cca428ae6f`  
		Last Modified: Wed, 16 Dec 2026 02:48:25 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:8.19.26` - unknown; unknown

```console
$ docker pull logstash@sha256:5d9ba08a15cffd50f1a6e396833ddd3ed9c0196f3dc912cac042250ed86494df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3794551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002da255c08c869763aecd2f40c3bf1e8f8c744db3dad83673b3477b99b45dfb`

```dockerfile
```

-	Layers:
	-	`sha256:65217881cdeafcfece2570947b35d50de0b65cbed5aabd6b6edc4f92ec5cf048`  
		Last Modified: Wed, 16 Dec 2026 02:48:21 GMT  
		Size: 3.8 MB (3758575 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b2c75ef38b5a672ed6e8fe415f688a56ea32bd0fedfbec50807ed5d5c9f0506`  
		Last Modified: Wed, 16 Dec 2026 02:48:21 GMT  
		Size: 36.0 KB (35976 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.5.8`

```console
$ docker pull logstash@sha256:15a7b6932e49b0e8e3f345bca0ddb7490593018c61eaa510dd3f58084e979411
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.8` - linux; amd64

```console
$ docker pull logstash@sha256:c263ef5547c930a9b7240c695ff86c162de0059d6b3b9381a8682e4955874522
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **533.0 MB (532969519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f03a09ae2c8182f549d263d11cd833e157d5c198b80b19da3517f101de9ab12`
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
# Fri, 18 Dec 2026 21:29:42 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:29:42 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:29:42 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 18 Dec 2026 21:29:42 GMT
WORKDIR /usr/share
# Fri, 18 Dec 2026 21:29:45 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.8-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.8 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:30:36 GMT
WORKDIR /usr/share/logstash
# Fri, 18 Dec 2026 21:30:36 GMT
USER 1000
# Fri, 18 Dec 2026 21:30:36 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 18 Dec 2026 21:30:36 GMT
LABEL org.label-schema.build-date=2026-12-07T20:20:01+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-07T20:20:01+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 18 Dec 2026 21:30:36 GMT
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
	-	`sha256:e37303451cc923f26eaae249822afca03f4446ae7dc84c1769c5c79cd1a7d71f`  
		Last Modified: Fri, 18 Dec 2026 21:31:58 GMT  
		Size: 4.8 MB (4759371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb954f892be7b11bc5ffdc9c9aa0a1e30b26acc21cf06f4a5cd11d749e8feb00`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 487.3 MB (487315887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b63339802371dbe04106e1e0a9637a02bb940f4af813ca04f1779004c057342`  
		Last Modified: Fri, 18 Dec 2026 21:31:58 GMT  
		Size: 6.5 KB (6538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2884f6f3ddfda176571c630d5f0dd3cc65740cce58b7a393545c1a46f92df6f`  
		Last Modified: Fri, 18 Dec 2026 21:31:58 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6262c0f27ee3d3c4aad260623d9d08ba2dca463369297bcde807f953cc9457`  
		Last Modified: Fri, 18 Dec 2026 21:31:59 GMT  
		Size: 352.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b465041a03eafac4c652dec4aab7f18dce9677b0eba374162a177b06d6f066d`  
		Last Modified: Fri, 18 Dec 2026 21:31:59 GMT  
		Size: 1.6 KB (1575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3a4f6d48e5b121153b2144dca5fae1f6cc1c8b93180761125a3cc3a8b238878`  
		Last Modified: Fri, 18 Dec 2026 21:31:59 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae136f18e686bdd72acb83ce9dfefec5f8e71a5a34c6cc7de6de893fe32c63e`  
		Last Modified: Fri, 18 Dec 2026 21:32:00 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbb759ea6914bf835adc5e94f27412e41af491abeeed98c9851340a24e40d338`  
		Last Modified: Fri, 18 Dec 2026 21:32:01 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.8` - unknown; unknown

```console
$ docker pull logstash@sha256:abe388fa83258e3678de7829bebb0d77b251a808b75694370eff030164113729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2330768 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b81d354ca3247e0312d308f1a6505da810765ad5d6354198db336c357396d6c4`

```dockerfile
```

-	Layers:
	-	`sha256:6ca2cd3260a28bc0689a93fdbee3439b878e505674e145f5cd1d6e5d402f4d8f`  
		Last Modified: Fri, 18 Dec 2026 21:31:58 GMT  
		Size: 2.3 MB (2300568 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d84a18e6bffb5f88d21935d38bad6ed2931385209a67e1787a301cf2cbdc7fc`  
		Last Modified: Fri, 18 Dec 2026 21:31:58 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.8` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:b5f2ba3b39275e6aeb4e1a5062e27823728edc6df9667266f7c757025c35953d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **529.4 MB (529369126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51fb1b02a3d096eb1ebea73950910c8b38538ffc7cf7c88a82ee6ec20c989afa`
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
# Fri, 18 Dec 2026 21:28:41 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:28:41 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:28:41 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 18 Dec 2026 21:28:41 GMT
WORKDIR /usr/share
# Fri, 18 Dec 2026 21:28:45 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:29:36 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.8-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.8 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
WORKDIR /usr/share/logstash
# Fri, 18 Dec 2026 21:29:37 GMT
USER 1000
# Fri, 18 Dec 2026 21:29:37 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Fri, 18 Dec 2026 21:29:37 GMT
LABEL org.label-schema.build-date=2026-12-07T20:20:01+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-07T20:20:01+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Fri, 18 Dec 2026 21:29:37 GMT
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
	-	`sha256:825631c8125c162a5a89b5aef7ece4d1e33bd19c99ca51d07ac513ec0b731ef7`  
		Last Modified: Fri, 18 Dec 2026 21:31:23 GMT  
		Size: 4.8 MB (4752766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a8823f60fa73982046e8642c74004e1887b59f8b3cd93c73b75f647b82424a`  
		Last Modified: Fri, 18 Dec 2026 21:31:32 GMT  
		Size: 485.6 MB (485601545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b27979842a336d2a520dbeacf2b0a2249eb3dd26d0f0d2e95b25751eb6e0c137`  
		Last Modified: Fri, 18 Dec 2026 21:31:22 GMT  
		Size: 6.5 KB (6540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b77cd72f445699ecffd7d1e8efa55af52bff4fea26aacdabdffe6d267e57371`  
		Last Modified: Fri, 18 Dec 2026 21:31:22 GMT  
		Size: 255.2 KB (255182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92573c846fd6e143d6af6b3d365a81a9c5d4dd6afd59ea1f1028e5c2b043d007`  
		Last Modified: Fri, 18 Dec 2026 21:31:24 GMT  
		Size: 351.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f34281613efbce24b687dc00c6dbc13bb2264d122707a574baed13fa9342628f`  
		Last Modified: Fri, 18 Dec 2026 21:31:24 GMT  
		Size: 1.6 KB (1578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d6b34c4ef0cb559767696791beda3990a77ffb58d7a8938c72cc3977a3f5f5c`  
		Last Modified: Fri, 18 Dec 2026 21:31:24 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7e789ca4d9463668b6248fb3b0222e634d6135135ec78d300d8fbea6326116e`  
		Last Modified: Fri, 18 Dec 2026 21:31:25 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d8ae98de047d7195a38ec0cbb40b66ea578534ba7fcd751f47e5b69fe54208c`  
		Last Modified: Fri, 18 Dec 2026 21:31:25 GMT  
		Size: 711.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.8` - unknown; unknown

```console
$ docker pull logstash@sha256:2bf52ed06aab71b986c0ae479012a96e27920d4dc9493f00869c1e879a97d15d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:888a5c216dd57cec6f820249e7771d1962825daaeedbd92168e5bf8406b43de9`

```dockerfile
```

-	Layers:
	-	`sha256:c109e7ed74cd965be9ad713d5d684ada43d288c8e48ac75c9d16b51dc5ff1f16`  
		Last Modified: Fri, 18 Dec 2026 21:31:22 GMT  
		Size: 2.3 MB (2299356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:867418e3a3bfc1aade0a4d8a296946bf1a7defb883183883de9b3ceda891189f`  
		Last Modified: Fri, 18 Dec 2026 21:31:22 GMT  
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
