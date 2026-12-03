<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.26`](#kibana81926)
-	[`kibana:9.4.10`](#kibana9410)
-	[`kibana:9.5.7`](#kibana957)

## `kibana:8.19.26`

```console
$ docker pull kibana@sha256:fd093fab3b2df25694026899433dc0e0c64610a7f8d12a4cf1a3f5138ea70321
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:8.19.26` - linux; amd64

```console
$ docker pull kibana@sha256:936611715a3580a85129d62a6967fe3371ab87124b5304b5107dac4fd2bf3d89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **457.3 MB (457281592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38f51bfcf13e6f63a4951b43b6beb48e2596b01da89d250c3e742f89bc67c57c`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 02 Dec 2026 05:16:13 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 02 Dec 2026 05:16:13 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:24:08 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 02 Dec 2026 05:24:09 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 05:24:09 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 02 Dec 2026 05:24:09 GMT
RUN fc-cache -v # buildkit
# Wed, 02 Dec 2026 05:24:09 GMT
WORKDIR /usr/share/kibana
# Wed, 02 Dec 2026 05:24:09 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 02 Dec 2026 05:24:09 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 05:24:09 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:24:09 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 02 Dec 2026 05:24:09 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:24:10 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 02 Dec 2026 05:24:11 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 02 Dec 2026 05:24:11 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 02 Dec 2026 05:24:11 GMT
LABEL org.label-schema.build-date=2026-11-19T01:08:25.034Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=0baf8aa34687497ca0b63168a93c358fc405bd59 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T01:08:25.034Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=0baf8aa34687497ca0b63168a93c358fc405bd59 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 02 Dec 2026 05:24:11 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 02 Dec 2026 05:24:11 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 02 Dec 2026 05:24:11 GMT
USER 1000
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31f57e0f95bb95e5872248136c79346110e9c480091cbc70f8387b83533f625a`  
		Last Modified: Wed, 02 Dec 2026 05:25:10 GMT  
		Size: 11.8 MB (11818633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1c91319892e436f47c968e8bf183ec7b3783699e01650f5f0bb2a559a5acc0`  
		Last Modified: Wed, 02 Dec 2026 05:25:17 GMT  
		Size: 399.0 MB (399025145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bec9ed4bfd28da0e10a5828ca2bab31de780b01fb37607dc23aad4f306c842d`  
		Last Modified: Wed, 02 Dec 2026 05:25:09 GMT  
		Size: 9.5 KB (9526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a488278d8ebe86213edd407651bec266c46393b3216d9818ab5fe1fa60e1f36`  
		Last Modified: Wed, 02 Dec 2026 05:25:10 GMT  
		Size: 16.5 MB (16460481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0f35cfece24b904b77862ca29b7340e75eed05ea792d5a2f065672c22abb8aa`  
		Last Modified: Wed, 02 Dec 2026 05:25:10 GMT  
		Size: 5.2 KB (5240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b1036eebbc431d4cb3d91765375e434892f388b9c005fa65394bbcc4022d38d`  
		Last Modified: Wed, 02 Dec 2026 05:25:11 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f493c7b523751b04feeef4dbf93fb39c474d6b140ab545b54d024a889dde352`  
		Last Modified: Wed, 02 Dec 2026 05:25:11 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f997da32f45b5255ab339866ad662bec2588d8ce339e733c0776e45b43e89c50`  
		Last Modified: Wed, 02 Dec 2026 05:25:11 GMT  
		Size: 4.8 KB (4822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c8cdaee8256e4a4b5f7b531efa5c507ce4d761bdf6394552573493f2eb0096`  
		Last Modified: Wed, 02 Dec 2026 05:25:12 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7def6dcb580d76d4389685c86dd3c264d19a5eabd7a6986884c1168e4fa526c9`  
		Last Modified: Wed, 02 Dec 2026 05:25:12 GMT  
		Size: 161.7 KB (161739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b18f2ba7037c28ddfb5021641618e7138b5980590ea1d7c53a2047ec8aa51c7`  
		Last Modified: Wed, 02 Dec 2026 05:25:13 GMT  
		Size: 1.2 KB (1225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.26` - unknown; unknown

```console
$ docker pull kibana@sha256:04b68825e0d52919ac543da0afe9e50b73251a4764378633f1cefc6d048b4096
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4766474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c96814a51398a57610451c8c3fdc841087fc5af68c18565ae14df2ae58cdd37`

```dockerfile
```

-	Layers:
	-	`sha256:4e9c32a07f212f10b4a153a664b908c2c76b30e031ec3527de78032da28b190a`  
		Last Modified: Wed, 02 Dec 2026 05:25:09 GMT  
		Size: 4.7 MB (4725547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:313ff2161accf2efcd05efe84985cdc2e25a885b34fa69f47d9f239d240e1732`  
		Last Modified: Wed, 02 Dec 2026 05:25:09 GMT  
		Size: 40.9 KB (40927 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:8.19.26` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:ca2c714465fb7f0e816e9b3130bb554d0d6e03fe7a24dbd56c17d60bc987ab9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **469.2 MB (469241397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e50149931110df6f842afdb1e473425270cfba11216259f0a7275bb79f2c36bc`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 02 Dec 2026 05:16:16 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 02 Dec 2026 05:16:16 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:05 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
RUN fc-cache -v # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
WORKDIR /usr/share/kibana
# Wed, 02 Dec 2026 05:23:06 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 05:23:06 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:23:06 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:23:07 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 02 Dec 2026 05:23:08 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 02 Dec 2026 05:23:08 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 02 Dec 2026 05:23:08 GMT
LABEL org.label-schema.build-date=2026-11-19T01:08:25.034Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=0baf8aa34687497ca0b63168a93c358fc405bd59 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T01:08:25.034Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=0baf8aa34687497ca0b63168a93c358fc405bd59 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 02 Dec 2026 05:23:08 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 02 Dec 2026 05:23:08 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 02 Dec 2026 05:23:08 GMT
USER 1000
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b226578e67fe05559389160ca7d6beaf0ba1479c5a0655804909b60825a9006f`  
		Last Modified: Wed, 02 Dec 2026 05:24:17 GMT  
		Size: 11.7 MB (11695548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e85a8534b016106cec4229e60003b1892eddbb2dac61e8d10b643ab8c506b251`  
		Last Modified: Wed, 02 Dec 2026 05:24:24 GMT  
		Size: 411.9 MB (411941408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1448987cc2261ea39ba5876fdf7d4f3b273ccb73b780c1682960c2fa6b5a68e`  
		Last Modified: Wed, 02 Dec 2026 05:24:16 GMT  
		Size: 9.1 KB (9095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:053cf97fb3765ab84169e214c8458494d6aaa04b5e808c9a7fe4e616c3389845`  
		Last Modified: Wed, 02 Dec 2026 05:24:17 GMT  
		Size: 16.5 MB (16460483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f5ed7b470f54632f9588eb0f537fbd5e2d5468850758bfa86d8ce9c341dbcb8`  
		Last Modified: Wed, 02 Dec 2026 05:24:17 GMT  
		Size: 5.2 KB (5237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e50aad79007e96772ebb7f3a9829eb916d6ccd0c30aff90df786123de5e1e60f`  
		Last Modified: Wed, 02 Dec 2026 05:24:19 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9a926362ea8ee240a2b3ccec2fbbff05d97622ca88228ee8d16775c4e84a26a`  
		Last Modified: Wed, 02 Dec 2026 05:24:19 GMT  
		Size: 394.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d4da90de88dabff463bcf266f0ce77297d11aa957445043c09abcb91a4d4554`  
		Last Modified: Wed, 02 Dec 2026 05:24:19 GMT  
		Size: 4.8 KB (4818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a01a6d085fdb98f11c2838222015fb2a0d45e7e0b776c85ee77763a7650d8974`  
		Last Modified: Wed, 02 Dec 2026 05:24:20 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdea798e183a5a8e813d73e96ba06eb3f606e5e571dc39e321a9987e02dd3c52`  
		Last Modified: Wed, 02 Dec 2026 05:24:20 GMT  
		Size: 158.2 KB (158250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deffa5ea8e5e8cbe7643b95c2d74632178976b602d04428c62fc53c976e39e49`  
		Last Modified: Wed, 02 Dec 2026 05:24:20 GMT  
		Size: 1.2 KB (1225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.26` - unknown; unknown

```console
$ docker pull kibana@sha256:ad184ce0c3a1ba66b78431d2c565fe951927e84b90e6bae3a9e0c1e6f59211d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4767786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:082c2479d7e6d8b5af0f40d6212c5ac4aecd5db82077ade438db9a2262ceb362`

```dockerfile
```

-	Layers:
	-	`sha256:70be1cfba427f3fce38dd9b7fff893a6ccef42317e06dae0c14cabddf68905aa`  
		Last Modified: Wed, 02 Dec 2026 05:24:17 GMT  
		Size: 4.7 MB (4726611 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a727498766cc8a8e4d8fa493d4ad123d51fd8202af6ef8ff1ef2a9830256fd4`  
		Last Modified: Wed, 02 Dec 2026 05:24:16 GMT  
		Size: 41.2 KB (41175 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.4.10`

```console
$ docker pull kibana@sha256:b8ce7864c446fa119a7f5bd8961329378a9ca2fed47aad51f8bb96784b4ed155
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.4.10` - linux; amd64

```console
$ docker pull kibana@sha256:bf88633a237a658a05cdde5f56907226c8d31ebb5fe62dd9332d98a18a4c9594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.8 MB (543825297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:116c790cf7057d8278892e037577d48c620afb5418c3e1037510f0dcde55f3fa`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 02 Dec 2026 19:58:07 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 02 Dec 2026 19:58:07 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:07:46 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 02 Dec 2026 20:07:46 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 20:07:46 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 02 Dec 2026 20:07:47 GMT
RUN fc-cache -v # buildkit
# Wed, 02 Dec 2026 20:07:47 GMT
WORKDIR /usr/share/kibana
# Wed, 02 Dec 2026 20:07:47 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 02 Dec 2026 20:07:47 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 20:07:47 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:07:47 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 02 Dec 2026 20:07:47 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:07:48 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 02 Dec 2026 20:07:49 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 02 Dec 2026 20:07:49 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 02 Dec 2026 20:07:49 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Wed, 02 Dec 2026 20:07:49 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Wed, 02 Dec 2026 20:07:49 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 20:07:49 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 02 Dec 2026 20:07:49 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 02 Dec 2026 20:07:49 GMT
USER 1000
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ad3f5da070e987d67798fe47934c3f729c787b3fb74571e3d39f6a8a9bb0e65`  
		Last Modified: Wed, 02 Dec 2026 20:09:04 GMT  
		Size: 19.3 MB (19308967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd86010dbc5b8d91954cb9e72fdccaea61595efc176d5484e22dff8471de001`  
		Last Modified: Wed, 02 Dec 2026 20:09:11 GMT  
		Size: 467.3 MB (467296118 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c1dad164b03e4583dc457e2b1f09158c3819bce51a092213de69087b29487c4`  
		Last Modified: Wed, 02 Dec 2026 20:09:03 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27529f5259ec0ecbe852c2192e2f0239103c6f6dd3bdcc3017a9fec31ce0fa45`  
		Last Modified: Wed, 02 Dec 2026 20:09:03 GMT  
		Size: 16.5 MB (16460484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d12526e8386d30c88962250a0db5d4e47419bc6cf63e31821325f432dbace06d`  
		Last Modified: Wed, 02 Dec 2026 20:09:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e1ea9a439fdb152f0d3e34317f2259174a6c2b26b210fbc977c9ce09595c5d`  
		Last Modified: Wed, 02 Dec 2026 20:09:05 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc466cddf2aba8562a3923abdbbd84c36bc9c76ad1112043c1551180203b7781`  
		Last Modified: Wed, 02 Dec 2026 20:09:05 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d824dffecf7b432deb7b50961e57b5ef2bf4f1b153d236ba860f638c143252`  
		Last Modified: Wed, 02 Dec 2026 20:09:05 GMT  
		Size: 4.9 KB (4930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d810fb0293bee5170c4023419f19370328d38ce7186262b0648f7dfef7b30505`  
		Last Modified: Wed, 02 Dec 2026 20:09:06 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82420e0268da3c0562fae8ef8f93a52539ad9d913ddf0f1b11867f88eb5bbe27`  
		Last Modified: Wed, 02 Dec 2026 20:09:06 GMT  
		Size: 74.5 KB (74526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2578ad292995ed64a45d3839b1aa3ec3e1fd0891679f2b4542f03ac69ab82eaf`  
		Last Modified: Wed, 02 Dec 2026 20:09:06 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:827cac942f0ca44b99896ac021145678f0069ba7ba830215d6dbceef0192fd45`  
		Last Modified: Wed, 02 Dec 2026 20:09:07 GMT  
		Size: 1.7 KB (1712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:c236720d0ad70593f384a9958fa15d8fc220dad8009c4b59f9720061fee590e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5682259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7cd2eccd8f532b55618e53154f96ec25b61186e08d4f0f8ba22e3acf1810a9f`

```dockerfile
```

-	Layers:
	-	`sha256:a8b824fdb4eb124b180855ed736a986b29cf8153dfcd89e77f1dba120d5451d9`  
		Last Modified: Wed, 02 Dec 2026 20:09:03 GMT  
		Size: 5.6 MB (5639026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0954c1aa8821e13b8f9aeb235eca979180707c54349f75af808476bbca71779`  
		Last Modified: Wed, 02 Dec 2026 20:09:03 GMT  
		Size: 43.2 KB (43233 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.4.10` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:192e650fd5d5f8de571cfa2f0aa6c8bbc4e29554ae0e94d929888717ace1608a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **554.8 MB (554787825 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74bd68c8002f78f10ae1bb04b6d00bc6b4a74f42844af721e25459130275e760`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 02 Dec 2026 19:56:03 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 02 Dec 2026 19:56:03 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:03:55 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 02 Dec 2026 20:03:56 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 20:03:56 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 02 Dec 2026 20:03:56 GMT
RUN fc-cache -v # buildkit
# Wed, 02 Dec 2026 20:03:56 GMT
WORKDIR /usr/share/kibana
# Wed, 02 Dec 2026 20:03:56 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 02 Dec 2026 20:03:56 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 20:03:56 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:03:56 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 02 Dec 2026 20:03:57 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:03:58 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 02 Dec 2026 20:03:59 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 02 Dec 2026 20:03:59 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 02 Dec 2026 20:03:59 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Wed, 02 Dec 2026 20:03:59 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Wed, 02 Dec 2026 20:03:59 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 20:03:59 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 02 Dec 2026 20:03:59 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 02 Dec 2026 20:03:59 GMT
USER 1000
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d1da66905a513527688176d899b2d98fb7a217a6e0e8ff638d34fd73c49a19b`  
		Last Modified: Wed, 02 Dec 2026 20:05:20 GMT  
		Size: 19.3 MB (19253733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e47bfca91c20fcee36a9cce95ba6697223f7eb7500c624ab1f7fa4976e38c1d0`  
		Last Modified: Wed, 02 Dec 2026 20:05:28 GMT  
		Size: 480.2 MB (480234370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f185f345f5048e6c1094c81a2a34988e9fbdccb33c360d767aacc113bfb30d`  
		Last Modified: Wed, 02 Dec 2026 20:05:19 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa88b35ee3325293851c2dabb3cf26d9dc97a156659c9688f6cc92f68560fd51`  
		Last Modified: Wed, 02 Dec 2026 20:05:20 GMT  
		Size: 16.5 MB (16460489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9e195f1d6dca3f04d6fe97c2d611227a4b813726781cdc44fef3adf4400306b`  
		Last Modified: Wed, 02 Dec 2026 20:05:20 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e41ec2749cd459711be8cbb5b93ce48520d001c25b52e8e813f29a8ad6e9a2cb`  
		Last Modified: Wed, 02 Dec 2026 20:05:22 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad884508c3d02f73db12fc6432012988e32fa04861b545d09395c232745cfb3`  
		Last Modified: Wed, 02 Dec 2026 20:05:22 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2590bee1fac1ff6aaf293d5b6da727f5addb1fd3d5387ec75b280784f188bc4f`  
		Last Modified: Wed, 02 Dec 2026 20:05:22 GMT  
		Size: 4.9 KB (4929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab2c52d9a8843c0a58f1e6465e8dc4e9cbae7bb767562006837e07eea55fb27b`  
		Last Modified: Wed, 02 Dec 2026 20:05:23 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6e1108db04cfbb131a9d20b4e5ff9115fa5a09f9a4ee1122ce06be05557b82`  
		Last Modified: Wed, 02 Dec 2026 20:05:23 GMT  
		Size: 73.4 KB (73448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15d5903b0203849907f2b0c1c00b939e7ba7c03a83cb7f2eca3b2722c80542b9`  
		Last Modified: Wed, 02 Dec 2026 20:05:23 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8627ed94c97d813be33700ecddc77db978faf98ca14434f781f00d7005ec72d`  
		Last Modified: Wed, 02 Dec 2026 20:05:24 GMT  
		Size: 1.7 KB (1709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:74decb8f51e5491c93319dcf1da1da83b80b2994397e32a1e46dbff35ff29198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5679406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61f3b763d75c9841ba1c87fc30055c21734548e033e81f9b35c85e656098c0a0`

```dockerfile
```

-	Layers:
	-	`sha256:a101e714713e81605a95cff3cba41b25620c51d4bf7d762aad180910a7cf4c8d`  
		Last Modified: Wed, 02 Dec 2026 20:05:19 GMT  
		Size: 5.6 MB (5635916 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b83e3fd01d6a5eeb95c290c46257cb4cd04f2d0ba498371f1b5461d3f59aaf6`  
		Last Modified: Wed, 02 Dec 2026 20:05:19 GMT  
		Size: 43.5 KB (43490 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.7`

```console
$ docker pull kibana@sha256:fae308901fedd4bc46f34427aff4b96584c5cf00b466b840518178ef88c718b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.7` - linux; amd64

```console
$ docker pull kibana@sha256:cef11e1f26da1a762de85b558423eafa6f3d09f05540e5ac3fc33272b403c048
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.4 MB (532393598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:575aa3618c565cd91630b6bb14d40938d097f765e2f664cd0434a33d9bcbe923`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 02 Dec 2026 19:58:08 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 02 Dec 2026 19:58:08 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:06:01 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 02 Dec 2026 20:06:02 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 20:06:02 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 02 Dec 2026 20:06:02 GMT
RUN fc-cache -v # buildkit
# Wed, 02 Dec 2026 20:06:02 GMT
WORKDIR /usr/share/kibana
# Wed, 02 Dec 2026 20:06:02 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 02 Dec 2026 20:06:02 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 20:06:02 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:06:02 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 02 Dec 2026 20:06:02 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:06:03 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 02 Dec 2026 20:06:04 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 02 Dec 2026 20:06:04 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 02 Dec 2026 20:06:04 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Wed, 02 Dec 2026 20:06:04 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Wed, 02 Dec 2026 20:06:04 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 20:06:04 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 02 Dec 2026 20:06:04 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 02 Dec 2026 20:06:04 GMT
USER 1000
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4d5f48bd4b58dbaa6ffea09f8ef738395f7b639b5eaf0c3ada0a6a95f019f02`  
		Last Modified: Wed, 02 Dec 2026 20:07:15 GMT  
		Size: 19.3 MB (19308930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:291e50c9d2c597d793a388129dc38796a37e2b4ed713d01abb2a7c66a843b6ae`  
		Last Modified: Wed, 02 Dec 2026 20:07:22 GMT  
		Size: 455.9 MB (455864384 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea12977adb5fdb7d19e94a4584e360ba8825e8da376668c246f9df996d8b2614`  
		Last Modified: Wed, 02 Dec 2026 20:07:14 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b9101c465dba11498f631c5900c59cc7ff82cbf89c1db66da6f7cff2a634dd8`  
		Last Modified: Wed, 02 Dec 2026 20:07:15 GMT  
		Size: 16.5 MB (16460487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:772eb88090a85570f5bdc63c7cf27b22f761d0594a710377ee8fbb9976f7b994`  
		Last Modified: Wed, 02 Dec 2026 20:07:15 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32acac8a9b376f569593013c8ca677090c457f6b43e00e45e89300bc62791961`  
		Last Modified: Wed, 02 Dec 2026 20:07:16 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0824f29d3aa97d0a28dc6b09b501aa3c44bd6247a7a0d8c55c0f683b3d16428`  
		Last Modified: Wed, 02 Dec 2026 20:07:16 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a27b750fa30100ecf4dfc6e2cbde9bf88935a6c732d1c75348844ec73e0fe91d`  
		Last Modified: Wed, 02 Dec 2026 20:07:16 GMT  
		Size: 5.0 KB (5009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9ba32d0d05e1078abd4df893d85da9797d4f7bc60910a1b11be59241218f4eb`  
		Last Modified: Wed, 02 Dec 2026 20:07:17 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2ef290bf7539cf02350722001880398c6f28f7e6da329df2a8ef669a060a107`  
		Last Modified: Wed, 02 Dec 2026 20:07:18 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c0d73bc140f01cf5c5399e9006854624260554fa5eb40ab923b592d8c9e38ed`  
		Last Modified: Wed, 02 Dec 2026 20:07:18 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:563aa63008d50ae21d3a0fd53d72228fc459389d941214c23fb57f2bddf0e300`  
		Last Modified: Wed, 02 Dec 2026 20:07:19 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:f102e9eb2e2044a691ccbecc629ba1a47e66bb47661e17096969e525059311d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5832676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:056a3cd2149bd246f9b27da3f1d67b59bc9f066674374ccfc08ab8c1300ed90e`

```dockerfile
```

-	Layers:
	-	`sha256:31aea20285f87330acb404ea1d664458df2b16bf3b74d37b1e9e6e1d2a25e084`  
		Last Modified: Wed, 02 Dec 2026 20:07:14 GMT  
		Size: 5.8 MB (5789450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5cf232ab6c5290e9d7c499f45ae7e4198335f92c5be7ad4d59f9a603ee609aa`  
		Last Modified: Wed, 02 Dec 2026 20:07:14 GMT  
		Size: 43.2 KB (43226 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.7` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:2e205d0aa89ca958158428a46e569b06c2d4f905cece436163a9f236923c044a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.3 MB (543324259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab2ee899496eceedf96a7e62953bc4214471051316f427ded09f288ed7bbe1cc`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 02 Dec 2026 19:56:04 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 02 Dec 2026 19:56:04 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:02:29 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 02 Dec 2026 20:02:29 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 20:02:29 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 02 Dec 2026 20:02:30 GMT
RUN fc-cache -v # buildkit
# Wed, 02 Dec 2026 20:02:30 GMT
WORKDIR /usr/share/kibana
# Wed, 02 Dec 2026 20:02:30 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 02 Dec 2026 20:02:30 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 20:02:30 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:02:30 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 02 Dec 2026 20:02:30 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:02:31 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 02 Dec 2026 20:02:31 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 02 Dec 2026 20:02:32 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 02 Dec 2026 20:02:32 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Wed, 02 Dec 2026 20:02:32 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Wed, 02 Dec 2026 20:02:32 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 20:02:32 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 02 Dec 2026 20:02:32 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 02 Dec 2026 20:02:32 GMT
USER 1000
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe077d5deb930aea3160d5e13ee8b011d26d3bad1a92d643eabcf8c6780f8994`  
		Last Modified: Wed, 02 Dec 2026 20:03:47 GMT  
		Size: 19.3 MB (19253824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b26c7f444327a4d55d27869fc525623c6a4d95142eaf136fc882d85936f857f`  
		Last Modified: Wed, 02 Dec 2026 20:03:55 GMT  
		Size: 468.8 MB (468770628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef6219a68a5e5d6f5a442c6659a8d846a29e2cabbb2303d545b9e2f14ffcca6`  
		Last Modified: Wed, 02 Dec 2026 20:03:45 GMT  
		Size: 9.1 KB (9099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1271bee8c73e0a6a3e76721a13921c06c3aeb374498bd2d30c7e2d6c74d904f6`  
		Last Modified: Wed, 02 Dec 2026 20:03:47 GMT  
		Size: 16.5 MB (16460488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bf4416780c1f9c82ca675dd35c2a37bd5d4aa0ca8e41fab4cc81ddb79d53109`  
		Last Modified: Wed, 02 Dec 2026 20:03:47 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c29bd98ffa1a5ad2ff8b1bc4532b65d43e57aa0f89e2da6ca223ef5d4ce32a0`  
		Last Modified: Wed, 02 Dec 2026 20:03:48 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15cba77e9d02f330698e9ce574fe6a9307966b97d969de30cc36317c406d88a2`  
		Last Modified: Wed, 02 Dec 2026 20:03:48 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53b6a51df994d0aa165003320cfd324dc279a67459f8eba6e9eec4a5d0924dae`  
		Last Modified: Wed, 02 Dec 2026 20:03:48 GMT  
		Size: 5.0 KB (5010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17d01224d8f92019fb0dbfb10673004ad09390f5af1e77385818c0381dfd5b8f`  
		Last Modified: Wed, 02 Dec 2026 20:03:49 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:884549db89436b3352f04b11a55ac909b36bba7c905709341ad156a713d5f410`  
		Last Modified: Wed, 02 Dec 2026 20:03:49 GMT  
		Size: 73.4 KB (73447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16b0ddf5fe811749a213c0a380d27454da5b6f69b02acf65b6f4211d605d9863`  
		Last Modified: Wed, 02 Dec 2026 20:03:49 GMT  
		Size: 1.1 KB (1053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e9fb7cad98798ca48cb65207b77e08cc87925db7b276ebe9588a10f0af3ef45`  
		Last Modified: Wed, 02 Dec 2026 20:03:50 GMT  
		Size: 1.7 KB (1710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:8078530c093958242e21fae6c9968642999bb64b896ae6ce5e4a1294d89c86b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5829823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b74b56aecc88afc133458581065bc57f7f4d1eab1d00c08685f44a8cd37d4cc6`

```dockerfile
```

-	Layers:
	-	`sha256:99dde21feb25683981fe17dd802e3dd30a50c2785417fc729782c36389a80242`  
		Last Modified: Wed, 02 Dec 2026 20:03:46 GMT  
		Size: 5.8 MB (5786340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91390121a3eab1c175b6cfce5b88d8606f3be9d51ec38bdd0badd735e85fe80e`  
		Last Modified: Wed, 02 Dec 2026 20:03:46 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
