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
$ docker pull logstash@sha256:a5a81b1bd0e49d1192b23de2aa263510552fb840d0ea09723b5bf0c868870576
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.5.8` - linux; amd64

```console
$ docker pull logstash@sha256:32e4dfa1e2077c4d398e654e54d46008b470fe07a505cd2c9a4bfbb27f335a6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **533.0 MB (532975224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1ca8f29f1e4e0eef99ab00da5abbfc823de38309132b1f3a615129dc71b32e3`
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
# Thu, 17 Dec 2026 00:49:49 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 00:49:49 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 00:49:49 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Thu, 17 Dec 2026 00:49:49 GMT
WORKDIR /usr/share
# Thu, 17 Dec 2026 00:49:54 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.8-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.8 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 00:50:45 GMT
WORKDIR /usr/share/logstash
# Thu, 17 Dec 2026 00:50:45 GMT
USER 1000
# Thu, 17 Dec 2026 00:50:45 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Thu, 17 Dec 2026 00:50:45 GMT
LABEL org.label-schema.build-date=2026-12-07T20:20:01+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-07T20:20:01+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Thu, 17 Dec 2026 00:50:45 GMT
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
	-	`sha256:68752406b2811913f8f71ba29aaf939a2be4742c9886ffedd6d46bdbdeb820d9`  
		Last Modified: Thu, 17 Dec 2026 00:52:18 GMT  
		Size: 4.8 MB (4760578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b840db5da2903de73407f56f031677e52a29787e905a9af9c91e1a62dd053688`  
		Last Modified: Thu, 17 Dec 2026 00:52:27 GMT  
		Size: 487.3 MB (487316228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:772b075698a90532bd544e52a680aa86f9f631a90171263b7ace2c29320ec210`  
		Last Modified: Thu, 17 Dec 2026 00:52:17 GMT  
		Size: 6.5 KB (6542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:352c1aa72fab76934143e848d9d164d018f4e0d9024365649ea3be18cba15d0c`  
		Last Modified: Thu, 17 Dec 2026 00:52:18 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bff6a30d94087f9bbff74ca0fba23aa7fd2070cbe2c26567b446cc65d476bef`  
		Last Modified: Thu, 17 Dec 2026 00:52:19 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e97641dc35b34784af0220f0172d4dd84120a70e4cc78f62ddd18c66c20b827`  
		Last Modified: Thu, 17 Dec 2026 00:52:19 GMT  
		Size: 1.6 KB (1576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:422ad483bd33412bc3b9ca52d621d8aa3dd5ebdc208d6cfecacdda21959a3e5e`  
		Last Modified: Thu, 17 Dec 2026 00:52:19 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c589cc01bad9cd8245a2e17ca45cab4301921a7c546e2a342907d0d6e18270c`  
		Last Modified: Thu, 17 Dec 2026 00:52:20 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b983b0af7921f62966de92f45e87a0df1dc8c7df5f7a7af570ffbeb12429508`  
		Last Modified: Thu, 17 Dec 2026 00:52:20 GMT  
		Size: 713.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.8` - unknown; unknown

```console
$ docker pull logstash@sha256:35819a10e4203ad4497827e941bd7469ce67ede664db238e84bbc4098e771872
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2330767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db99deade99890ed000063483ce8e25f730e270fd770ca37e1b0acff37d4a61`

```dockerfile
```

-	Layers:
	-	`sha256:f9410422409039198ca76f256312f238d802901ad868924e3f9851ee2e8cd0b5`  
		Last Modified: Thu, 17 Dec 2026 00:52:18 GMT  
		Size: 2.3 MB (2300568 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178df7e29d2770b46576e2f047a69629f13ef3800e613af66c98256f30d7cfb8`  
		Last Modified: Thu, 17 Dec 2026 00:52:17 GMT  
		Size: 30.2 KB (30199 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.5.8` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:660661844842c4fc7f1555b3c0cada6457774f82f3972b1a900c4bb33a1b9331
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **529.3 MB (529323295 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8063609f3a02d9835b25ca9c740e03eb7bffb67959743b99526a33d5de51ab0a`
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
# Thu, 17 Dec 2026 00:37:46 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 00:37:46 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 00:37:46 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Thu, 17 Dec 2026 00:37:46 GMT
WORKDIR /usr/share
# Thu, 17 Dec 2026 00:37:51 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.5.8-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.5.8 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 00:38:41 GMT
WORKDIR /usr/share/logstash
# Thu, 17 Dec 2026 00:38:41 GMT
USER 1000
# Thu, 17 Dec 2026 00:38:41 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Thu, 17 Dec 2026 00:38:41 GMT
LABEL org.label-schema.build-date=2026-12-07T20:20:01+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-07T20:20:01+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Thu, 17 Dec 2026 00:38:41 GMT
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
	-	`sha256:24165a8c11e1d74edb4d46bcc479465b9daec110c7055ef47c650244eaac7d97`  
		Last Modified: Thu, 17 Dec 2026 00:40:16 GMT  
		Size: 4.7 MB (4749432 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b266584e5cd044d2b141c58f673828fa8f9d830d6ef8b798f4b65417180e4b88`  
		Last Modified: Thu, 17 Dec 2026 00:40:25 GMT  
		Size: 485.6 MB (485601196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5837bdda6d66694314bf3c30446ca191e6b9c63c26b9b990b01a6962860e8572`  
		Last Modified: Thu, 17 Dec 2026 00:40:16 GMT  
		Size: 6.5 KB (6541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18fdd7c54dc45870aeaffd6d1aa59388e9e4b1ccbbd16d2c61fc5e4ec1df67c8`  
		Last Modified: Thu, 17 Dec 2026 00:40:16 GMT  
		Size: 255.2 KB (255186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8526b2e0e67edf50bec3ad3fad36ce0534f49067c84df2fbf96c181ab5fa629f`  
		Last Modified: Thu, 17 Dec 2026 00:40:17 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f98f3b14295839c8b2b4d63bec0ca94cc813f091347436417660ff83f95ed42`  
		Last Modified: Thu, 17 Dec 2026 00:40:17 GMT  
		Size: 1.6 KB (1576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:904a8a2bbd7afa1db838f1ad03f6830f125b5424a22c5313aca61a820634d891`  
		Last Modified: Thu, 17 Dec 2026 00:40:17 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3f01e0eb947aba2bb6e04484fcaa75fd61138dfd7b9d6e29e071a9648df95f6`  
		Last Modified: Thu, 17 Dec 2026 00:40:18 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1571648b06e154eb6ae240d1ade94da807333e06c24b331891bbffcf6650ec35`  
		Last Modified: Thu, 17 Dec 2026 00:40:18 GMT  
		Size: 713.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.5.8` - unknown; unknown

```console
$ docker pull logstash@sha256:d9c2529c726c289240ae192fa4cf99d835a7f434fd9e48c5383363cf7d4f4b42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46116d2d0c5c125056856ff5b59431bf32979c538d6dca3afe87be6c67f8c00c`

```dockerfile
```

-	Layers:
	-	`sha256:22d5bcec325044c6f38ac9c013582f00029007fbe6d3aacd69ba2d4364c9be5e`  
		Last Modified: Thu, 17 Dec 2026 00:40:16 GMT  
		Size: 2.3 MB (2299356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f0622801a05cc5f431f108020cb814d6f465641672d42af4569412fd8523702`  
		Last Modified: Thu, 17 Dec 2026 00:40:16 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json

## `logstash:9.6.0`

```console
$ docker pull logstash@sha256:09657d98f389e43599f8db4d52af7481a0a3af6f6436af3fab5febcf76206ded
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `logstash:9.6.0` - linux; amd64

```console
$ docker pull logstash@sha256:1962aba997b6c227f74be7ddbf92be9ecd9f778aa7da28bd924b65baed789026
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **534.0 MB (534045234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:206c02f3ea768cf127e5a5c4cb4a4fe23e54fb5c85feb7f796b0d19d1451d277`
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
# Thu, 17 Dec 2026 19:54:45 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 19:54:45 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 19:54:45 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Thu, 17 Dec 2026 19:54:45 GMT
WORKDIR /usr/share
# Thu, 17 Dec 2026 19:54:48 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Thu, 17 Dec 2026 19:55:40 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.6.0-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.6.0 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Thu, 17 Dec 2026 19:55:40 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Thu, 17 Dec 2026 19:55:40 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Thu, 17 Dec 2026 19:55:40 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Thu, 17 Dec 2026 19:55:41 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Thu, 17 Dec 2026 19:55:41 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Thu, 17 Dec 2026 19:55:41 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Thu, 17 Dec 2026 19:55:41 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 19:55:41 GMT
WORKDIR /usr/share/logstash
# Thu, 17 Dec 2026 19:55:41 GMT
USER 1000
# Thu, 17 Dec 2026 19:55:41 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Thu, 17 Dec 2026 19:55:41 GMT
LABEL org.label-schema.build-date=2026-11-18T21:45:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-11-18T21:45:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Thu, 17 Dec 2026 19:55:41 GMT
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
	-	`sha256:8863aa73ac65bca40bcb8bdb11033f868d1bc657760908cce3e2631df7524f06`  
		Last Modified: Thu, 17 Dec 2026 19:57:05 GMT  
		Size: 4.8 MB (4760616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96620da6fa3b872f09754a1e9fd09a9a1750884d38824c7017ff0c35544d30bc`  
		Last Modified: Thu, 17 Dec 2026 19:57:14 GMT  
		Size: 488.4 MB (488386196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c469e549a33ce8face5589809c3440d040cf8484347bd34950f829dc1926a9ff`  
		Last Modified: Thu, 17 Dec 2026 19:57:05 GMT  
		Size: 6.5 KB (6541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6633f1677fe157d615294215c036c9d624f711217fe9653e25df6ee9ba70489b`  
		Last Modified: Thu, 17 Dec 2026 19:57:05 GMT  
		Size: 255.2 KB (255185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3359d08418f17761cabb72e0681e635223e1e2e003048618f67ce882e897a195`  
		Last Modified: Thu, 17 Dec 2026 19:57:06 GMT  
		Size: 352.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:398b3ddcf709ee9d64128ce50450a2c1b0f60105c9673526213226cfa38970a2`  
		Last Modified: Thu, 17 Dec 2026 19:57:06 GMT  
		Size: 1.6 KB (1582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:274c8e8ea09d8f99a8ae9ac002707a2f79ba2da17bba8caf47e041a69bd949ab`  
		Last Modified: Thu, 17 Dec 2026 19:57:06 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa7aaf74849fb75018022aab486f0d77b32ed77f7cba3bbdf239d1db4ab1d2b7`  
		Last Modified: Thu, 17 Dec 2026 19:57:07 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:224cb837b9e563a4c330b1e74e6474853d339fc5dc93176c796e3a9e26ce43ff`  
		Last Modified: Thu, 17 Dec 2026 19:57:07 GMT  
		Size: 712.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.6.0` - unknown; unknown

```console
$ docker pull logstash@sha256:85077a6a802217229f683c4cc66fab1e99ddc38175e60f04f2cb211adebaa661
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329242 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0743256551f1b1745a6dabfd7f5f7e4c634b78defce8cad33e7e53a48b9ca445`

```dockerfile
```

-	Layers:
	-	`sha256:2a3ecf62c2bef8a5491888811052fe4bb7b8e21d268de516070071cf910ebe0e`  
		Last Modified: Thu, 17 Dec 2026 19:57:05 GMT  
		Size: 2.3 MB (2299042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d439fbd7d1ed3f9dbc766e4fba73014c6bdee13aff91f55f6a8128201210a21`  
		Last Modified: Thu, 17 Dec 2026 19:57:04 GMT  
		Size: 30.2 KB (30200 bytes)  
		MIME: application/vnd.in-toto+json

### `logstash:9.6.0` - linux; arm64 variant v8

```console
$ docker pull logstash@sha256:4dfcaffa340ea80ad4de6b7fdf1f4b1ba5706ffacf988f4ee5aa7ef52cfb7bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.4 MB (530402525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3559f758a517b3cfca90746830443b8266fbae7d2da76854cf7b07b35fbf7b96`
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
# Thu, 17 Dec 2026 19:55:25 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 19:55:25 GMT
ENV PATH=/usr/share/logstash/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 19:55:25 GMT
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
# Thu, 17 Dec 2026 19:55:25 GMT
WORKDIR /usr/share
# Thu, 17 Dec 2026 19:55:28 GMT
RUN microdnf install -y procps findutils tar gzip &&   microdnf install -y openssl &&   microdnf install -y which shadow-utils &&   microdnf clean all # buildkit
# Thu, 17 Dec 2026 19:56:19 GMT
RUN groupadd --gid 1000 logstash &&   adduser --uid 1000 --gid 1000   --home "/usr/share/logstash"   --no-create-home   logstash &&   arch="$(rpm --query --queryformat='%{ARCH}' rpm)" &&   curl --fail --location --output logstash.tar.gz https://artifacts.elastic.co/downloads/logstash/logstash-9.6.0-linux-${arch}.tar.gz &&   tar -zxf logstash.tar.gz -C /usr/share &&   rm logstash.tar.gz &&   mv /usr/share/logstash-9.6.0 /usr/share/logstash &&   chown -R logstash:root /usr/share/logstash &&   chmod -R g=u /usr/share/logstash &&   mkdir /licenses &&   mv /usr/share/logstash/NOTICE.TXT /licenses/NOTICE.TXT &&   mv /usr/share/logstash/LICENSE.txt /licenses/LICENSE.txt &&   find /usr/share/logstash -type d -exec chmod g+s {} \; &&   ln -s /usr/share/logstash /opt/logstash # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chown=logstash:root env2yaml/classes /usr/share/logstash/env2yaml/classes/ # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chown=logstash:root env2yaml/lib /usr/share/logstash/env2yaml/lib/ # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chmod=0755 env2yaml/env2yaml /usr/local/bin/env2yaml # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chown=logstash:root config/pipelines.yml config/log4j2.properties config/log4j2.file.properties /usr/share/logstash/config/ # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chown=logstash:root config/logstash-full.yml /usr/share/logstash/config/logstash.yml # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chown=logstash:root pipeline/default.conf /usr/share/logstash/pipeline/logstash.conf # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
COPY --chmod=0755 bin/docker-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 19:56:20 GMT
WORKDIR /usr/share/logstash
# Thu, 17 Dec 2026 19:56:20 GMT
USER 1000
# Thu, 17 Dec 2026 19:56:20 GMT
EXPOSE map[5044/tcp:{} 9600/tcp:{}]
# Thu, 17 Dec 2026 19:56:20 GMT
LABEL org.label-schema.build-date=2026-11-18T21:45:49+00:00 org.label-schema.license=Elastic License org.label-schema.name=logstash org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/logstash org.label-schema.vcs-url=https://github.com/elastic/logstash org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-11-18T21:45:49+00:00 org.opencontainers.image.description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' org.opencontainers.image.licenses=Elastic License org.opencontainers.image.title=logstash org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0 description=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' license=Elastic License maintainer=info@elastic.co name=logstash summary=Logstash is a free and open server-side data processing pipeline that ingests data from a multitude of sources, transforms it, and then sends it to your favorite 'stash.' vendor=Elastic
# Thu, 17 Dec 2026 19:56:20 GMT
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
	-	`sha256:128daebd7ff29585d77bb2095684405733ce53685abf298de180780bc43a0b07`  
		Last Modified: Thu, 17 Dec 2026 19:57:55 GMT  
		Size: 4.7 MB (4749442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a5b5d0a7d1d795a44face920eee2524baf72eaeb1d8d2cd4bce814ebe728b68`  
		Last Modified: Thu, 17 Dec 2026 19:58:03 GMT  
		Size: 486.7 MB (486680413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dc0f61a3ba9c64b2218f378fe602a05899a083ca7558badc8d91a7ab18f4483`  
		Last Modified: Thu, 17 Dec 2026 19:57:54 GMT  
		Size: 6.5 KB (6542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deefcc78e0f1b663319ca4272be3e7a30c1469d20e1b030b4311831ce11eb11b`  
		Last Modified: Thu, 17 Dec 2026 19:57:54 GMT  
		Size: 255.2 KB (255187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:559105d5e2e07d36278d1585c4bdc2f97d4fdeaecb580b11709c0b85cb1a82e4`  
		Last Modified: Thu, 17 Dec 2026 19:57:56 GMT  
		Size: 355.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3272e87f680494fcabe627f9e0b3d073600731c2e15756f29604d9a19b2da7a6`  
		Last Modified: Thu, 17 Dec 2026 19:57:56 GMT  
		Size: 1.6 KB (1578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:613c7e1c1b24324c5034ee9efa4185d2cd6fe9dce9fc3ba4d2c6961ce4895741`  
		Last Modified: Thu, 17 Dec 2026 19:57:56 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f9b0735d9ae8b844cff4daf6161cb1aa1311f526abce6cb11cb07a198374333`  
		Last Modified: Thu, 17 Dec 2026 19:57:57 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d41e73f2044722ccfe385d1286c06aa8bb035d487c61cc744001004d8bc5fec`  
		Last Modified: Thu, 17 Dec 2026 19:57:57 GMT  
		Size: 713.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `logstash:9.6.0` - unknown; unknown

```console
$ docker pull logstash@sha256:a9ce20b9bd7c46bd788112c35373ebb6a3632556e1f9d3b102ecbde63f943eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2328107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09a7490f80e837cdf52bc14cde62887965d4b286433f24ee2c5f2daf5de09cde`

```dockerfile
```

-	Layers:
	-	`sha256:874884390b65e547694859c39152ded8be7d9060728b312cc09f0640c36bf858`  
		Last Modified: Thu, 17 Dec 2026 19:57:55 GMT  
		Size: 2.3 MB (2297830 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91ac80851d8a5b83bd22f9ecac6c6e9f8da1d886d46e737a698ceab55d361632`  
		Last Modified: Thu, 17 Dec 2026 19:57:54 GMT  
		Size: 30.3 KB (30277 bytes)  
		MIME: application/vnd.in-toto+json
