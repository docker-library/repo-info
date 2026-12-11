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
$ docker pull kibana@sha256:84f14d1003302a406aa42118e51cd8b49468baf371a74156dac834cafd6dc5e4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.4.10` - linux; amd64

```console
$ docker pull kibana@sha256:0887c1f43a0486fa87993ff0450a4f6451512af85625bc0b59f31b345da67a33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.8 MB (543792951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d977d17e2f579d6a23f3f35fe54b5bf61d30c97fe9cd71270895541972a244b9`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 11 Dec 2026 00:30:35 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 11 Dec 2026 00:30:35 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:40:43 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 11 Dec 2026 00:40:44 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:40:44 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 11 Dec 2026 00:40:44 GMT
RUN fc-cache -v # buildkit
# Fri, 11 Dec 2026 00:40:44 GMT
WORKDIR /usr/share/kibana
# Fri, 11 Dec 2026 00:40:44 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 11 Dec 2026 00:40:44 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:40:44 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:40:44 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 11 Dec 2026 00:40:44 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:40:45 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 11 Dec 2026 00:40:46 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 11 Dec 2026 00:40:46 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 11 Dec 2026 00:40:46 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Fri, 11 Dec 2026 00:40:46 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 11 Dec 2026 00:40:46 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:40:46 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 11 Dec 2026 00:40:46 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 11 Dec 2026 00:40:46 GMT
USER 1000
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ee2d80a9ea16ee48965a81d1a0853f0b776610d96215186a09d4b4c3fea09f1`  
		Last Modified: Fri, 11 Dec 2026 00:41:54 GMT  
		Size: 19.3 MB (19312125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8c81293d813d1a885537105d2b87f56f67e24de6a5eff6bb4294bf82bda0c7e`  
		Last Modified: Fri, 11 Dec 2026 00:42:03 GMT  
		Size: 467.3 MB (467288991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3afe9998c1b1f3f9bf91fedde259ac85c342ec9621a04e4f3fada6e895be7304`  
		Last Modified: Fri, 11 Dec 2026 00:41:53 GMT  
		Size: 9.5 KB (9529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cbd42ad2a44d80b95bb92783993f7df195445d0de19519dfcf52684d94c32a1`  
		Last Modified: Fri, 11 Dec 2026 00:41:55 GMT  
		Size: 16.5 MB (16460489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec63f9401c9f85f12e67bcdfea49280bec1c117a924ebece148dc062b1214c6e`  
		Last Modified: Fri, 11 Dec 2026 00:41:55 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ab8b4962e246d198a4c23ba6cf2fcff75c0f12c371aa6dc9d70037c36178bd5`  
		Last Modified: Fri, 11 Dec 2026 00:41:56 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdfa37aa6ecafd6f089a61e267409905215de446e8d52ccc6e07605aeef482d0`  
		Last Modified: Fri, 11 Dec 2026 00:41:56 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954896c21e83ba2888e41f5b0e9426540029921b06fc4e11dba1288ee370592b`  
		Last Modified: Fri, 11 Dec 2026 00:41:56 GMT  
		Size: 4.9 KB (4926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff6e3747b2548cbf2ab2f53e36d760e3c0398f9a4830787530a7e187309493c3`  
		Last Modified: Fri, 11 Dec 2026 00:41:57 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5644e9020c0d68a5141f73de5cf7daae23a05c062e6817209ac03cec6e3239bd`  
		Last Modified: Fri, 11 Dec 2026 00:41:57 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:352886a9b74ad95b9e2709c07b449b3a7b2478c57ca436fd26f1603cdecd5ff8`  
		Last Modified: Fri, 11 Dec 2026 00:41:58 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:917179df6268007f170bc1d52933ac3f9caf24ba60c65b314eeeba738247b840`  
		Last Modified: Fri, 11 Dec 2026 00:41:59 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:9033dc46cfe630677fac964ee7c27c8e5c06d6849f96c8b44c76c3d30d6f5dd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5682309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa24d42aa596d832f60de05e2c35d2815056e2fe40a17d239c0ceaabba45fa28`

```dockerfile
```

-	Layers:
	-	`sha256:1c2b6cd85cc2d8b3766d8c0b4a19493a6e4c7c2f8b8f0da4666891ae73ee3c94`  
		Last Modified: Fri, 11 Dec 2026 00:41:54 GMT  
		Size: 5.6 MB (5639076 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a12b87b182c53400278b3c736bc127b9286b9c83f4d402ee26c6da807b80404e`  
		Last Modified: Fri, 11 Dec 2026 00:41:53 GMT  
		Size: 43.2 KB (43233 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.4.10` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:87f8b826d8a034c3c2a5df2aff9faf2d21358f0e6316536aa9178424978458b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **554.7 MB (554748459 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7855798474b9ae7a78270007a6a1d5edd14c7c4f01857f7350cea760a6d08d0`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 11 Dec 2026 00:29:53 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 11 Dec 2026 00:29:53 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:37:44 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 11 Dec 2026 00:37:44 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:37:44 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 11 Dec 2026 00:37:45 GMT
RUN fc-cache -v # buildkit
# Fri, 11 Dec 2026 00:37:45 GMT
WORKDIR /usr/share/kibana
# Fri, 11 Dec 2026 00:37:45 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 11 Dec 2026 00:37:45 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:37:45 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:37:45 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 11 Dec 2026 00:37:45 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:37:46 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 11 Dec 2026 00:37:47 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 11 Dec 2026 00:37:47 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 11 Dec 2026 00:37:47 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Fri, 11 Dec 2026 00:37:47 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 11 Dec 2026 00:37:47 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:37:47 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 11 Dec 2026 00:37:47 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 11 Dec 2026 00:37:47 GMT
USER 1000
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8de36563333134c7811c3c36c390f478fb251411f5fd16087619e6d7d7de7d4`  
		Last Modified: Fri, 11 Dec 2026 00:39:09 GMT  
		Size: 19.3 MB (19256863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:630924c14b97ff2885b7b3fe50d9cc7679e3fd3ef12079f41f2a3e5499a6d1c2`  
		Last Modified: Fri, 11 Dec 2026 00:39:18 GMT  
		Size: 480.2 MB (480227013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bdd351cbf168be6af1ad1da8cf3998c5c3346ac2dd747be08e51e1ae5b4a6cf`  
		Last Modified: Fri, 11 Dec 2026 00:39:08 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcacf69a7121eb6c83bee5c3955e233143682d779e28f587e30c78bfb557fdfe`  
		Last Modified: Fri, 11 Dec 2026 00:39:09 GMT  
		Size: 16.5 MB (16460487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2724c4c280f27fe21fbd61f01470a1c8eb01fd4fd2db4446624b0046f0f18923`  
		Last Modified: Fri, 11 Dec 2026 00:39:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca5c138f69697c51bbe8dbc7032e20eafc3144111a52af9e7ca2d968b0f2a6b4`  
		Last Modified: Fri, 11 Dec 2026 00:39:10 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d12ccc1b244519b22de074eb1245c9b88bf8342ecce5e7461de159c125ab1b`  
		Last Modified: Fri, 11 Dec 2026 00:39:11 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddc539015631d74cda14356120361eaaa92f578b3259c24f7c5125bf920cee2f`  
		Last Modified: Fri, 11 Dec 2026 00:39:11 GMT  
		Size: 4.9 KB (4926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9bd9dd9500d9f210c125e6bd2ab787a8744cb63f0fa0fa4abfdc7950622fd9b`  
		Last Modified: Fri, 11 Dec 2026 00:39:12 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d01b2c10014449adb1a2c7c9682436c2c6ee325267f2d975e1b3fa0c9c321ec`  
		Last Modified: Fri, 11 Dec 2026 00:39:12 GMT  
		Size: 73.4 KB (73447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53eed597d679a85c6bbfcd9ee078d106865ed3e87fb64711a55824b18b07f2cf`  
		Last Modified: Fri, 11 Dec 2026 00:39:12 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f471c87148ccf90ac98bdb908f5fa22adf1aa679416b42d0d546857a630e8de3`  
		Last Modified: Fri, 11 Dec 2026 00:39:13 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:5dd207045f2dc7aae639e10aedb3168a5d2381486de2aaad036bfdf57a9d3603
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5679456 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:909da45f62e1d4123f11426da79fae08958077d7b3f779418d926abeda1634b9`

```dockerfile
```

-	Layers:
	-	`sha256:8d0c17713868ffbedb26e7a59185256781ea8a835169a6f276142db8ac95388d`  
		Last Modified: Fri, 11 Dec 2026 00:39:08 GMT  
		Size: 5.6 MB (5635966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d49dd2a53ffd49848610f6e79176df6e7a44678559356f69973ea42153903e15`  
		Last Modified: Fri, 11 Dec 2026 00:39:08 GMT  
		Size: 43.5 KB (43490 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.7`

```console
$ docker pull kibana@sha256:264a21d2a7ecfb026e87b79b19633784b5faecaf13c9ae22e9441b9e850f1bd6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.7` - linux; amd64

```console
$ docker pull kibana@sha256:319637378659169fa7b4ab521bdf797bf70e9ed4a520f1116820f03a861d7c6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.4 MB (532375027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fc034f4cffbab550a09d2067c50d2964ca790629001d1d483f45988e32bca30`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 11 Dec 2026 00:30:41 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 11 Dec 2026 00:30:41 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:38:01 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 11 Dec 2026 00:38:02 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:38:02 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 11 Dec 2026 00:38:02 GMT
RUN fc-cache -v # buildkit
# Fri, 11 Dec 2026 00:38:02 GMT
WORKDIR /usr/share/kibana
# Fri, 11 Dec 2026 00:38:02 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 11 Dec 2026 00:38:02 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:38:02 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:38:02 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 11 Dec 2026 00:38:02 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:38:03 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 11 Dec 2026 00:38:04 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 11 Dec 2026 00:38:04 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 11 Dec 2026 00:38:04 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Fri, 11 Dec 2026 00:38:04 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 11 Dec 2026 00:38:04 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:38:04 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 11 Dec 2026 00:38:04 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 11 Dec 2026 00:38:04 GMT
USER 1000
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b95e61b847aa16fb16fa179b34e16a36b075f6e40e819009eaa7aa9946e8e5f2`  
		Last Modified: Fri, 11 Dec 2026 00:39:09 GMT  
		Size: 19.3 MB (19312096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0849dbe1c0868d0f4752103b359a3c7b85529944e3b3911a0199ef527b8393`  
		Last Modified: Fri, 11 Dec 2026 00:39:17 GMT  
		Size: 455.9 MB (455871011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69c22b76b62ba25b79b2eec7e1140917044fceb07609c11fe3e1eb2e79b77231`  
		Last Modified: Fri, 11 Dec 2026 00:39:08 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d2bc9ebc27e1cd5be43335c59f465ece982bae2f36c76923d73749a85ea4333`  
		Last Modified: Fri, 11 Dec 2026 00:39:09 GMT  
		Size: 16.5 MB (16460486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c10d1a70a266c345492535d15dfd877a75f55913cc0bf4281036a3022d7d8f2`  
		Last Modified: Fri, 11 Dec 2026 00:39:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3d5d0d8752119cc8d13a3f95b7d55a5437d26cf826dfceee5d6ef4ece0dd70`  
		Last Modified: Fri, 11 Dec 2026 00:39:10 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b9ed93149a08a605492918756e1afce07ea03eb360228ae697cd15402922aee`  
		Last Modified: Fri, 11 Dec 2026 00:39:10 GMT  
		Size: 394.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d38dfd7856d397655c83af4f415767c7d7a045aed1ca9875fcdf048dd544f18`  
		Last Modified: Fri, 11 Dec 2026 00:39:11 GMT  
		Size: 5.0 KB (5009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bbe22a01fc2d3d52b49728bf7f18bf426ff7a39cf02077a0cba6a7c1d33e3ef`  
		Last Modified: Fri, 11 Dec 2026 00:39:12 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:473f61e34cd565bb4f10f4f29d1710ba806ab91c70b4fdc2588ad74bc968a991`  
		Last Modified: Fri, 11 Dec 2026 00:39:12 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83c07363c31acabf6505fc22040f9db0e8353d829ce309f79ed22681560141dc`  
		Last Modified: Fri, 11 Dec 2026 00:39:12 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83e1f2bbc130161b551788a2c007e5a503b440a2cd29b1d018e058181f0d4ac2`  
		Last Modified: Fri, 11 Dec 2026 00:39:13 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:6786b891e1c8dc2064288158d9154ea82174f79a08f28d98a9acbbe7adb867c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5832725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:823a5a683abc1786b6dc951f7519bff748a73a76e57367f8d06a7dd7987935fa`

```dockerfile
```

-	Layers:
	-	`sha256:91387093623d1d05faaea85418cad575230dae07707493bb0959ef0757d29a32`  
		Last Modified: Fri, 11 Dec 2026 00:39:08 GMT  
		Size: 5.8 MB (5789500 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9bc27a42803ec1fa573d1c766c704388c56b3a7017034adde0641e625b292a8e`  
		Last Modified: Fri, 11 Dec 2026 00:39:08 GMT  
		Size: 43.2 KB (43225 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.7` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:87915d9e0e7c8739098d3bcf5a093961ffc2032cfb2f3731b5bdfe926ea6071b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.3 MB (543293499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce162415b26a9a22451cc3e17e5e4875298253f7c141dcd53bc189cf541f25e2`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
EXPOSE map[5601/tcp:{}]
# Fri, 11 Dec 2026 00:29:55 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:36:20 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 11 Dec 2026 00:36:21 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:36:21 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 11 Dec 2026 00:36:21 GMT
RUN fc-cache -v # buildkit
# Fri, 11 Dec 2026 00:36:21 GMT
WORKDIR /usr/share/kibana
# Fri, 11 Dec 2026 00:36:21 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 11 Dec 2026 00:36:21 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:36:21 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:36:21 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 11 Dec 2026 00:36:21 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:36:22 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 11 Dec 2026 00:36:23 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 11 Dec 2026 00:36:23 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 11 Dec 2026 00:36:23 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Fri, 11 Dec 2026 00:36:23 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 11 Dec 2026 00:36:23 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:36:23 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 11 Dec 2026 00:36:23 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 11 Dec 2026 00:36:23 GMT
USER 1000
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21ba6cb532282a353732bce58d93a806958a6afbd4339428a0ba5a389ffd4de0`  
		Last Modified: Fri, 11 Dec 2026 00:37:40 GMT  
		Size: 19.3 MB (19256895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2818c5231c103d1ae6ef44d5ded5551bc4d2959b3643fdad82555c2a7c247ff`  
		Last Modified: Fri, 11 Dec 2026 00:37:47 GMT  
		Size: 468.8 MB (468771954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8793e11f7af3cb1bd2c7b35cd707e11bbb73c91bdbf97cd5c342acd205d343ab`  
		Last Modified: Fri, 11 Dec 2026 00:37:38 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d225a9fd5ddc7b794bd1805db02b1cb3e234074448552d41eab2a5c31abe590c`  
		Last Modified: Fri, 11 Dec 2026 00:37:40 GMT  
		Size: 16.5 MB (16460487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd3ef72d51627403caa08219b0f0fe7cca306bf7743f39ee9fa52d20df238587`  
		Last Modified: Fri, 11 Dec 2026 00:37:40 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a094ad1ab55c884bd04f20a7c7df5a3e15fdcde4050dc94f0d1182fdf53e7e8`  
		Last Modified: Fri, 11 Dec 2026 00:37:41 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48d6622ddd9cffc127355cad405e7de7c7cfb6fa3dcc16a9b575ed88f4bb040b`  
		Last Modified: Fri, 11 Dec 2026 00:37:41 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1ad2c95bb29a6eea181de90ed207f9f1ee0d21011788d2c91b888eb547bc622`  
		Last Modified: Fri, 11 Dec 2026 00:37:42 GMT  
		Size: 5.0 KB (5007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64d7fe2e5610a4f16aaedec5d599f5bb700c5c679b33a41357a0f81a258b8c75`  
		Last Modified: Fri, 11 Dec 2026 00:37:42 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:841b851742aaa119b03819d462b42b39299d113a850f51db437a1dfd506c74ce`  
		Last Modified: Fri, 11 Dec 2026 00:37:43 GMT  
		Size: 73.4 KB (73442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c34021d7d3a998c3700a6d0a09089f61cafb9bd96c550a2abc066526d58e58b8`  
		Last Modified: Fri, 11 Dec 2026 00:37:43 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02060a88e2d8eb5e69121139b6216bafe8b7e7ead6fc8f1f326b38a08a77d180`  
		Last Modified: Fri, 11 Dec 2026 00:37:44 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:cd147c1196f3846d74706f4e375f742400d1864ed782a37c1fbb2b61e049dcd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5829873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:802d785b35a0c9a7cbcf428854dc8285f9cd8557a4de5534df9933c8f7cff35e`

```dockerfile
```

-	Layers:
	-	`sha256:fbb8b7ad034eb2e20e5c797f6d1a6ee103469b50298c4f9529d21e4d09e4ff6a`  
		Last Modified: Fri, 11 Dec 2026 00:37:39 GMT  
		Size: 5.8 MB (5786390 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d7266ff4a1fd310b36244799c54736b6fa5f0bfc93c7c463e92e33e813d9ffa`  
		Last Modified: Fri, 11 Dec 2026 00:37:38 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
