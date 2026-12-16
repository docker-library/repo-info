<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `logstash`

-	[`logstash:8.19.26`](#logstash81926)
-	[`logstash:9.4.10`](#logstash9410)
-	[`logstash:9.5.7`](#logstash957)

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
