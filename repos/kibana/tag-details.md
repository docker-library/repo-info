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
$ docker pull kibana@sha256:db19ec5a81b00b11ded0a4703df1f0d8c2d759435d93d0d002157289ea467ca8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.4.10` - linux; amd64

```console
$ docker pull kibana@sha256:4f3e203fa80f64614851360da880995b62ea64461b07c9d7f26c87b6efc4b728
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.8 MB (543810601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7112fefdbca314c07fb61e26af514225f2f69298e41ca81167b9115ab9a22d81`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:26:33 GMT
EXPOSE map[5601/tcp:{}]
# Thu, 10 Dec 2026 00:26:33 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:35:48 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Thu, 10 Dec 2026 00:35:49 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:35:49 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Thu, 10 Dec 2026 00:35:49 GMT
RUN fc-cache -v # buildkit
# Thu, 10 Dec 2026 00:35:49 GMT
WORKDIR /usr/share/kibana
# Thu, 10 Dec 2026 00:35:49 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Thu, 10 Dec 2026 00:35:49 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:35:49 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:35:49 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Thu, 10 Dec 2026 00:35:49 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:35:50 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Thu, 10 Dec 2026 00:35:51 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Thu, 10 Dec 2026 00:35:51 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Thu, 10 Dec 2026 00:35:51 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Thu, 10 Dec 2026 00:35:51 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Thu, 10 Dec 2026 00:35:51 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:35:51 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Thu, 10 Dec 2026 00:35:51 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Thu, 10 Dec 2026 00:35:51 GMT
USER 1000
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b7683d53951cf9469dc28da2c042a94a9aec30e4af5719889a3a22a1fecb4a1`  
		Last Modified: Thu, 10 Dec 2026 00:37:08 GMT  
		Size: 19.3 MB (19310697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e409b021b81800b9c7f2015e9cec697441139df6bc31a963a0444e5d4b86ddf7`  
		Last Modified: Thu, 10 Dec 2026 00:37:27 GMT  
		Size: 467.3 MB (467291961 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18730d5e4216fc23bb01b90fa62b066072b6d07d855f0b132656fedc2b627e5`  
		Last Modified: Thu, 10 Dec 2026 00:37:05 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc9993447dd8d00017711692550b2ff8a53eb6dea666ead305fe225e842425b6`  
		Last Modified: Thu, 10 Dec 2026 00:37:08 GMT  
		Size: 16.5 MB (16460493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c14bc467b74ffee47c634dafeb422f7469893a2b42e1cc641cd0618057ded5b3`  
		Last Modified: Thu, 10 Dec 2026 00:37:07 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff51eabb69d764eca893a3c313aed047976bbabc2dd115ca45c0a299fac298b5`  
		Last Modified: Thu, 10 Dec 2026 00:37:09 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98b48759618f818b1727bc25079340d9b2059e7a0466dcae9366a3ca27f97b7`  
		Last Modified: Thu, 10 Dec 2026 00:37:10 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5a0410c9ec1a39e55fbe7cc4c518a88f84e737749ba97cc785dbeaa5908f28`  
		Last Modified: Thu, 10 Dec 2026 00:37:10 GMT  
		Size: 4.9 KB (4929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a35a24956f64e9f2b89b1ac919c14374eb89af7a57070da26cb863228038fe6`  
		Last Modified: Thu, 10 Dec 2026 00:37:11 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a4dee84e05e65c2f13294c9663231d6947a0209d6f5c4ab719a586ddd29d47c`  
		Last Modified: Thu, 10 Dec 2026 00:37:11 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8002fb0b7b0b6a1e1886cbba97f5e15d8866ee3c39b3478cb9e421f2a51c891`  
		Last Modified: Thu, 10 Dec 2026 00:37:12 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18d056b437d0cc429c9cd70c3535ed7e6735391f1c0c6a4e3c0b5eabc84c552`  
		Last Modified: Thu, 10 Dec 2026 00:37:13 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:8236f2e2157d45d6f6c9f750e0fad506863b11b53b717189543c7d54d6d82c4f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5682291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cc0dbdd510df1b072eefe343c3d74f81a5914eb386436a092de44f1f0eb60bb`

```dockerfile
```

-	Layers:
	-	`sha256:b58c7fddbfd4a1373b33f4b2ce6b268e438d773c0bc90f5743aff8b2160a58fd`  
		Last Modified: Thu, 10 Dec 2026 00:37:06 GMT  
		Size: 5.6 MB (5639058 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77e0f5bfd4c60199c6708c9fa6d2c35fe835a02a97960069c360853086ed102e`  
		Last Modified: Thu, 10 Dec 2026 00:37:06 GMT  
		Size: 43.2 KB (43233 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.4.10` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:de22d9b8a2fd8ccef3d8dd4ddcd0fa2a21571b2a9a319158f7c7b71ea1cd1065
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **554.8 MB (554762838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5003934dd3a5bd8115387f6bb4b85815fd7131b58aa7d5061fd593e784357a1`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:19 GMT
EXPOSE map[5601/tcp:{}]
# Thu, 10 Dec 2026 00:25:19 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:32:48 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Thu, 10 Dec 2026 00:32:49 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:32:49 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Thu, 10 Dec 2026 00:32:49 GMT
RUN fc-cache -v # buildkit
# Thu, 10 Dec 2026 00:32:49 GMT
WORKDIR /usr/share/kibana
# Thu, 10 Dec 2026 00:32:49 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Thu, 10 Dec 2026 00:32:49 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:32:49 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:32:49 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Thu, 10 Dec 2026 00:32:49 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:32:50 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Thu, 10 Dec 2026 00:32:51 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Thu, 10 Dec 2026 00:32:51 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Thu, 10 Dec 2026 00:32:51 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Thu, 10 Dec 2026 00:32:51 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Thu, 10 Dec 2026 00:32:51 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:32:51 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Thu, 10 Dec 2026 00:32:51 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Thu, 10 Dec 2026 00:32:51 GMT
USER 1000
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a3e92e4e821383b493673fbfe0796d4e06d55b2c0ca6507efcd6c64e470f38`  
		Last Modified: Thu, 10 Dec 2026 00:34:12 GMT  
		Size: 19.3 MB (19258112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32aab98ac95fa4ea02ff817dc426c0daa2ccf8d6e120cbc9e5f4de76058b86bb`  
		Last Modified: Thu, 10 Dec 2026 00:34:20 GMT  
		Size: 480.2 MB (480234438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95890a3eeadbe95895846d5a4d3ac399fb60c8b6561314644284b9c93679ee57`  
		Last Modified: Thu, 10 Dec 2026 00:34:11 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9a1e4c024690b17976303867936245645f6da8927fec8d31a07f824d08ae4ed`  
		Last Modified: Thu, 10 Dec 2026 00:34:12 GMT  
		Size: 16.5 MB (16460484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bad2b2c2f8f6cae3b0d2cd74c64fae17d18b26cd8813609f54809d6fa2d96197`  
		Last Modified: Thu, 10 Dec 2026 00:34:12 GMT  
		Size: 5.2 KB (5222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d8412442067a1935bc79be3c4ea3725e548f726a06f28597b8ac1b77305b33c`  
		Last Modified: Thu, 10 Dec 2026 00:34:14 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:309ce2f529eddae2a511948f1c7852fd97773926e3871ac5e1627f18d679fa7e`  
		Last Modified: Thu, 10 Dec 2026 00:34:14 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42ac6ab0b69984318e9561d32642f3d7496e688756f60af83eb664d4859de4ac`  
		Last Modified: Thu, 10 Dec 2026 00:34:14 GMT  
		Size: 4.9 KB (4929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90ba7be478b693414635e68430b586371f7b79c9b9d444a0244ea2fdd965761e`  
		Last Modified: Thu, 10 Dec 2026 00:34:15 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd740f630446fddae2ab870eca60f789b10ace2275876d488f78179b1f056dce`  
		Last Modified: Thu, 10 Dec 2026 00:34:15 GMT  
		Size: 73.4 KB (73448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c774938efb1536cf122bd5e88b3fab3e80df195ecff34f642678efbaaf78fc9`  
		Last Modified: Thu, 10 Dec 2026 00:34:15 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe4b29d35cde6cb129cd050b8aec105711c8515a1734e58194dafc951fcfe66`  
		Last Modified: Thu, 10 Dec 2026 00:34:16 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:ac1cd512fb8ab17b051688b21c6c0e3f9bfc7e1fb23ee5e5f267570fd3fbf658
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5679438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61394ea2aa87aec80d282424826887919960997b0541c285cb8cbab05016c7d5`

```dockerfile
```

-	Layers:
	-	`sha256:b2724146a390ac54239ff8d3cae3144fef5d6904650de857cf84810d1883c7d2`  
		Last Modified: Thu, 10 Dec 2026 00:34:11 GMT  
		Size: 5.6 MB (5635948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20e2304bead3b6fbc1133421ae7a9c3be2bf3bb7e2b7bbad9a03a804aff67b55`  
		Last Modified: Thu, 10 Dec 2026 00:34:11 GMT  
		Size: 43.5 KB (43490 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.7`

```console
$ docker pull kibana@sha256:54a93bc18d9c678d4f6028936437c7af2465f19c2fec2a3dacaa0be9b4b22920
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.7` - linux; amd64

```console
$ docker pull kibana@sha256:fe016d736bedbd920eecc655f4beb25e43dd420d54f512a800d1f84a66bc2a8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.4 MB (532383218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98c0637d484c2c883b662e0a61367d50738f33ca446098d373d735e53be6aec5`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:26:33 GMT
EXPOSE map[5601/tcp:{}]
# Thu, 10 Dec 2026 00:26:33 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:34:18 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Thu, 10 Dec 2026 00:34:19 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:34:19 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Thu, 10 Dec 2026 00:34:19 GMT
RUN fc-cache -v # buildkit
# Thu, 10 Dec 2026 00:34:19 GMT
WORKDIR /usr/share/kibana
# Thu, 10 Dec 2026 00:34:19 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Thu, 10 Dec 2026 00:34:19 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:34:19 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:34:19 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Thu, 10 Dec 2026 00:34:19 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:34:20 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Thu, 10 Dec 2026 00:34:20 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Thu, 10 Dec 2026 00:34:20 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Thu, 10 Dec 2026 00:34:20 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Thu, 10 Dec 2026 00:34:20 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Thu, 10 Dec 2026 00:34:20 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:34:20 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Thu, 10 Dec 2026 00:34:20 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Thu, 10 Dec 2026 00:34:20 GMT
USER 1000
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea74f30ad2a3d820feada922474454adf9d88f487b9b49f2351bbfe21a7f971`  
		Last Modified: Thu, 10 Dec 2026 00:35:26 GMT  
		Size: 19.3 MB (19310678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd78ebe4ee7b74dc1963a9b069c8c7197211680fc6982d737f015b59a130f6ea`  
		Last Modified: Thu, 10 Dec 2026 00:35:33 GMT  
		Size: 455.9 MB (455864519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9430309e0196663a1d075edf190a6fa42b2941f80c90b0a24451bd56cc70ce2`  
		Last Modified: Thu, 10 Dec 2026 00:35:25 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747bb8074974576ac83578e4fc43321d8bdb8462042cf6d0e553d2d9e7273227`  
		Last Modified: Thu, 10 Dec 2026 00:35:26 GMT  
		Size: 16.5 MB (16460488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b571dc07411b287eb287f99ee68742913220765e4ee8bcc909e4eaec8ec32ac9`  
		Last Modified: Thu, 10 Dec 2026 00:35:26 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ab24cb7460bd96dc9da5cb19e155ac2d9c842202e554f34d333503b51d1eac2`  
		Last Modified: Thu, 10 Dec 2026 00:35:27 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ce9990649944a3a1312c986f3e93d55583813b8407a4174cb7a3d91bdefc7e5`  
		Last Modified: Thu, 10 Dec 2026 00:35:27 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb40811a3c5d297e302a145e91c89e21436f622a3b650e1f8b0ffc51a436d397`  
		Last Modified: Thu, 10 Dec 2026 00:35:27 GMT  
		Size: 5.0 KB (5010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c20d8d0fcb8fc8f852c74e0fddd60c912be272718fa2c2ff9b5303cd9d060eff`  
		Last Modified: Thu, 10 Dec 2026 00:35:29 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e5dcf5f982d55e0454efc7901933eff1fe4d5014e644c3810e76d189afe038c`  
		Last Modified: Thu, 10 Dec 2026 00:35:29 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fb3be8d5462618ac3e0caec7b033793f67a8f3de6097d8cde2992ccf1ca5c92`  
		Last Modified: Thu, 10 Dec 2026 00:35:29 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0887f1a1f76b6dc70dd0365eb8fbff7f38875bd8fe6a8ab34a3868da9532fe6`  
		Last Modified: Thu, 10 Dec 2026 00:35:30 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:6fe6b5cada576a5a128fccf1dd37b18fbb1684ba6920d35d6250a4ea523451f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5832708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6586c849b5cde6428e895668fde14bb5bff97532c69af4ce46caae123dc71008`

```dockerfile
```

-	Layers:
	-	`sha256:b33d3631e52f6c7e4e229dd0b493423dfa4c7c88bff50dce744a00564adb424b`  
		Last Modified: Thu, 10 Dec 2026 00:35:25 GMT  
		Size: 5.8 MB (5789482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a250b5c6c67a9d27d0b4d900bfdc75effd42a9b32d9f9c8466e55c6a6e6a9cb`  
		Last Modified: Thu, 10 Dec 2026 00:35:25 GMT  
		Size: 43.2 KB (43226 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.7` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:0aa716c0df9bcb9360337b1a6223ca836c94f261750d87871f3c4d9756165a22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.3 MB (543303125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b145687a7623ae271efb47db97fe6bf84ad928892865230109d36e611af07c84`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:41 GMT
EXPOSE map[5601/tcp:{}]
# Thu, 10 Dec 2026 00:25:41 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:31:42 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Thu, 10 Dec 2026 00:31:42 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:31:42 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Thu, 10 Dec 2026 00:31:42 GMT
RUN fc-cache -v # buildkit
# Thu, 10 Dec 2026 00:31:43 GMT
WORKDIR /usr/share/kibana
# Thu, 10 Dec 2026 00:31:43 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Thu, 10 Dec 2026 00:31:43 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:31:43 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:31:43 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Thu, 10 Dec 2026 00:31:43 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:31:43 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Thu, 10 Dec 2026 00:31:44 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Thu, 10 Dec 2026 00:31:44 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Thu, 10 Dec 2026 00:31:44 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Thu, 10 Dec 2026 00:31:44 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Thu, 10 Dec 2026 00:31:45 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:31:45 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Thu, 10 Dec 2026 00:31:45 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Thu, 10 Dec 2026 00:31:45 GMT
USER 1000
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d78004f1fc25f01ba31f37de353434cd0daec9758763d68db6e051d66c4e47f`  
		Last Modified: Thu, 10 Dec 2026 00:33:00 GMT  
		Size: 19.3 MB (19258443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff9b73618daf01994632564a2e314dad79eb2e1d7931e90c66406b1288f4d246`  
		Last Modified: Thu, 10 Dec 2026 00:33:08 GMT  
		Size: 468.8 MB (468774305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f113debcf11e811b776b5b33172f0f54c31cb066ccde56b20142f58f3031964`  
		Last Modified: Thu, 10 Dec 2026 00:32:59 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4013b87ce89d4686b00ae77d87cf31aa267fcc4bfccc315a1ec808b12bc5bdb`  
		Last Modified: Thu, 10 Dec 2026 00:33:00 GMT  
		Size: 16.5 MB (16460492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdfcbad4cce4cbf4ed974019dea2bfb677af3053aa1217b2216b743b850f62d7`  
		Last Modified: Thu, 10 Dec 2026 00:33:00 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a3b5ecd68005853215f6f95bdde1c42c2c92d85851e71c88352ee8ef02451c`  
		Last Modified: Thu, 10 Dec 2026 00:33:01 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b986c5b3bc3b9ca46672beb61070b29173123267264880e201f09a9ebe11fdbe`  
		Last Modified: Thu, 10 Dec 2026 00:33:01 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b38e543c21cbf0d17bc1c01bf0e058be1b7f004978a50a814cfc9094f18ec3d`  
		Last Modified: Thu, 10 Dec 2026 00:33:02 GMT  
		Size: 5.0 KB (5009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86d6401170970efb2d3287c697a8fbb06340082d76b88943fcce93f989c4eead`  
		Last Modified: Thu, 10 Dec 2026 00:33:03 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d4f18a9aba82e54d9dc8151e48fa14a745ecc3701637b46812a4bdc973b0cba`  
		Last Modified: Thu, 10 Dec 2026 00:33:03 GMT  
		Size: 73.4 KB (73448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dc7223e96e7b01b7f57bf43e42d497cb015e8a7b164f8351cd4c0851da88999`  
		Last Modified: Thu, 10 Dec 2026 00:33:03 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df79a4c17f748923701020abadd993bac2233e2de4151eb7a2020fff45205756`  
		Last Modified: Thu, 10 Dec 2026 00:33:04 GMT  
		Size: 1.7 KB (1709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:8503aba7fdbd504e7728ec4c93b03d20ca2bb5606565dc0a6218e0c2e51f3488
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5829855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:705a1d5aec92873b019d5561d10d29c3c668b5f440df039a047ebb674aeda36d`

```dockerfile
```

-	Layers:
	-	`sha256:980027975ea3682236c2a37a59d26c7174553d8cd0af7e696bc6c814d3b00201`  
		Last Modified: Thu, 10 Dec 2026 00:32:59 GMT  
		Size: 5.8 MB (5786372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03731efad27860797c0e310a93718d697cd8489db237b3221bfc627e4d963844`  
		Last Modified: Thu, 10 Dec 2026 00:32:59 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
