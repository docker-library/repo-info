<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.26`](#kibana81926)
-	[`kibana:9.4.10`](#kibana9410)
-	[`kibana:9.5.7`](#kibana957)

## `kibana:8.19.26`

```console
$ docker pull kibana@sha256:6adc448ce3083211b911bb455d6abbd0a71fba1b1c0fe826fde4dd8a798ff5bd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:8.19.26` - linux; amd64

```console
$ docker pull kibana@sha256:a14f40ec3b248b6e6a22a2c7672352b9ff1ff4c3a15d9d9939261388b0a863d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **454.9 MB (454886294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc694bd20a9f9a60ed115cbd04fb27d5f777c7f146cb9c1aded0660097426a86`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 25 Nov 2026 23:45:46 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 25 Nov 2026 23:45:46 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 23:53:15 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 25 Nov 2026 23:53:15 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 25 Nov 2026 23:53:16 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 25 Nov 2026 23:53:16 GMT
RUN fc-cache -v # buildkit
# Wed, 25 Nov 2026 23:53:16 GMT
WORKDIR /usr/share/kibana
# Wed, 25 Nov 2026 23:53:16 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 25 Nov 2026 23:53:16 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 25 Nov 2026 23:53:16 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 25 Nov 2026 23:53:16 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 25 Nov 2026 23:53:16 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 23:53:17 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 25 Nov 2026 23:53:17 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 25 Nov 2026 23:53:17 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 25 Nov 2026 23:53:17 GMT
LABEL org.label-schema.build-date=2026-11-19T01:08:25.034Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=0baf8aa34687497ca0b63168a93c358fc405bd59 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T01:08:25.034Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=0baf8aa34687497ca0b63168a93c358fc405bd59 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 25 Nov 2026 23:53:17 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 25 Nov 2026 23:53:17 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 25 Nov 2026 23:53:17 GMT
USER 1000
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83cf950eb7c9d367f2c4822d9a12303a2b3239716f36fcad20104f2f894c6071`  
		Last Modified: Wed, 25 Nov 2026 23:54:20 GMT  
		Size: 9.4 MB (9428513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:569394910f9eabeb7063b2856fab36a69c9619759c538b716b4e995f17ba9d94`  
		Last Modified: Wed, 25 Nov 2026 23:54:28 GMT  
		Size: 399.0 MB (399020471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4779e9b97368c8fb2cbedeab37a911b31cba8c934c4a81c930f113c152c1c351`  
		Last Modified: Wed, 25 Nov 2026 23:54:20 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b804a55216cc60234c4b1150de12f808a89e4a035908fe8d3915bbcd4897dd7`  
		Last Modified: Wed, 25 Nov 2026 23:54:21 GMT  
		Size: 16.5 MB (16460491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c204540b7c2a9066ceff45f8dcf97e863504cc46a6b05c3ec9d84b5f094b5b9`  
		Last Modified: Wed, 25 Nov 2026 23:54:21 GMT  
		Size: 5.2 KB (5243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f62db2fc00c8e4421dfd018d87d832da4acc4d2851290fd9f40cfcc913f4810`  
		Last Modified: Wed, 25 Nov 2026 23:54:22 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ddec47908214e933597a2256530dd97a248f30a0dc6e0dac1d112d18ea325f4`  
		Last Modified: Wed, 25 Nov 2026 23:54:22 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d323c27b72f912ca823e02da32cde735e94201d25a1d32440f4baa3e664370b2`  
		Last Modified: Wed, 25 Nov 2026 23:54:22 GMT  
		Size: 4.8 KB (4824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eeee56600e5ebf7bf36761edd455a2970721debf56877584082ee9a59912abc`  
		Last Modified: Wed, 25 Nov 2026 23:54:23 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f1b439bf4931df0d3878a92c7f864643a2dffaddd0cb91724fb2e51ae130090`  
		Last Modified: Wed, 25 Nov 2026 23:54:23 GMT  
		Size: 161.7 KB (161739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e278112e7a52ffbda6c7b87a09cc4ef41170d7cf726ab5246cd0ffa3b83ba447`  
		Last Modified: Wed, 25 Nov 2026 23:54:23 GMT  
		Size: 1.2 KB (1221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.26` - unknown; unknown

```console
$ docker pull kibana@sha256:e09bdb32fec251d8c1d5a9693c9e601298eddd1e9f28d646153d2992ad49e8cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4771613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08a438f43b52bf25624ff9e3f07591ef5d27033ea48f6bb317d3454b6e28a0d9`

```dockerfile
```

-	Layers:
	-	`sha256:9ab89743c20c5e6a72331891dfe2c3b9bf625169d813aea63a971db18e9392b7`  
		Last Modified: Wed, 25 Nov 2026 23:54:20 GMT  
		Size: 4.7 MB (4730698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d86c0398d5df3b58d6b9fdb693e019bddaff13581bc948e01bc29df71e09f84a`  
		Last Modified: Wed, 25 Nov 2026 23:54:19 GMT  
		Size: 40.9 KB (40915 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:8.19.26` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:779f5f8bd2fcd7700f61fb3698d30b8498e98d7375c48ab535f05c33d0447860
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **467.0 MB (467001785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05d60363f7ffa96db92b372b34f267f685a131d2662bc4a9f7ccb55e77c3ba28`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 25 Nov 2026 23:45:11 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 25 Nov 2026 23:45:11 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 23:51:55 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 25 Nov 2026 23:51:56 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 25 Nov 2026 23:51:56 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 25 Nov 2026 23:51:56 GMT
RUN fc-cache -v # buildkit
# Wed, 25 Nov 2026 23:51:56 GMT
WORKDIR /usr/share/kibana
# Wed, 25 Nov 2026 23:51:56 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 25 Nov 2026 23:51:56 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 25 Nov 2026 23:51:56 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 25 Nov 2026 23:51:56 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 25 Nov 2026 23:51:56 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 23:51:57 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 25 Nov 2026 23:51:58 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 25 Nov 2026 23:51:58 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 25 Nov 2026 23:51:58 GMT
LABEL org.label-schema.build-date=2026-11-19T01:08:25.034Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=0baf8aa34687497ca0b63168a93c358fc405bd59 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T01:08:25.034Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=0baf8aa34687497ca0b63168a93c358fc405bd59 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 25 Nov 2026 23:51:58 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 25 Nov 2026 23:51:58 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 25 Nov 2026 23:51:58 GMT
USER 1000
```

-	Layers:
	-	`sha256:6542099f24f28e8effaa18375a01b636d7898b6807da55b7c2d7a7a8d9eb103c`  
		Last Modified: Tue, 10 Nov 2026 20:09:25 GMT  
		Size: 29.0 MB (28965318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9fa43ee063473dadc599934e9fcb3232c31989adc9537d97e49609b8b1e56c2`  
		Last Modified: Wed, 25 Nov 2026 23:53:05 GMT  
		Size: 9.4 MB (9446820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbf2bb149c503f2e7b5d9280ea1233fa42e283ad0723ab61fb7f4292dd3c62e9`  
		Last Modified: Wed, 25 Nov 2026 23:53:12 GMT  
		Size: 411.9 MB (411949542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9d76493ac8fa7282c0b16ca3817521dc39ad2dbbd9f726f7bf3bb5fc8105329`  
		Last Modified: Wed, 25 Nov 2026 23:53:04 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:970d43ab8db81ed5852df2f731edc00feebee50e3e3ec287af771849c7bfdd36`  
		Last Modified: Wed, 25 Nov 2026 23:53:05 GMT  
		Size: 16.5 MB (16460494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57d0a78845c641005eb09d78183a9f3a4da776aac152cb020fcd98fcc2108041`  
		Last Modified: Wed, 25 Nov 2026 23:53:06 GMT  
		Size: 5.2 KB (5242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:308bb3a1c6e38b9807dc1d60207c3901b88049e9c418cdc3b9dc08335acfe73a`  
		Last Modified: Wed, 25 Nov 2026 23:53:07 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f3c4125f8298f3b6b3e148046c52520fbda8afc4e5acad1dd51ac0de97995d6`  
		Last Modified: Wed, 25 Nov 2026 23:53:07 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc59e6db340667a5c842058d39413e8c588d12dc3f1e55807542af6ae8a0151`  
		Last Modified: Wed, 25 Nov 2026 23:53:07 GMT  
		Size: 4.8 KB (4825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57309bcb625ce3488222d7a811cab61a92816bfce56568a367f31c3e222926f3`  
		Last Modified: Wed, 25 Nov 2026 23:53:08 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:602cd54db84461a9fba9bac78742e0c867659ad5e81ce02e88cd023eac309725`  
		Last Modified: Wed, 25 Nov 2026 23:53:08 GMT  
		Size: 158.3 KB (158255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a75e45230d98d6efddaef743aabe97a46c68931efb000ea8ad0b0e582c243024`  
		Last Modified: Wed, 25 Nov 2026 23:53:08 GMT  
		Size: 1.2 KB (1224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.26` - unknown; unknown

```console
$ docker pull kibana@sha256:13aab3b27614d31b7729f0a9983277a46c43057ac7f8ec5bb5ab884adc65fa5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4772925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:950bd4dd808a6e9f77c9c0294f0ef970b1577b96657c0034c47336070116ea67`

```dockerfile
```

-	Layers:
	-	`sha256:2dd84ba6d0dc8f2dbc91d1c3801376368fac6ce954d8223488dbf50e4bd13a0e`  
		Last Modified: Wed, 25 Nov 2026 23:53:05 GMT  
		Size: 4.7 MB (4731762 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db737b7d13b9711b1fe29f5c042eaca3f9f6a48b492c68ad12a07c51e4228056`  
		Last Modified: Wed, 25 Nov 2026 23:53:04 GMT  
		Size: 41.2 KB (41163 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.4.10`

```console
$ docker pull kibana@sha256:7a3e65a012fe365690a0e35bcda442a3bca39061c7071b1c41aabf1d0155b2e9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.4.10` - linux; amd64

```console
$ docker pull kibana@sha256:0c601c32c7119be1c4b044794f7ecf4419f3b2b6266c6124af8185d8c2df2965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.8 MB (543823324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:856e0949bd9827e2a4a86fbefaf1a631b0730796caa3b78e7b0919722303e112`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Tue, 01 Dec 2026 18:41:45 GMT
EXPOSE map[5601/tcp:{}]
# Tue, 01 Dec 2026 18:41:45 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:51:11 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Tue, 01 Dec 2026 18:51:12 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:51:12 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Tue, 01 Dec 2026 18:51:12 GMT
RUN fc-cache -v # buildkit
# Tue, 01 Dec 2026 18:51:12 GMT
WORKDIR /usr/share/kibana
# Tue, 01 Dec 2026 18:51:12 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Tue, 01 Dec 2026 18:51:12 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:51:12 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:51:12 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Tue, 01 Dec 2026 18:51:12 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:51:13 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Tue, 01 Dec 2026 18:51:14 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Tue, 01 Dec 2026 18:51:14 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Tue, 01 Dec 2026 18:51:14 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Tue, 01 Dec 2026 18:51:14 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Tue, 01 Dec 2026 18:51:14 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:51:14 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Tue, 01 Dec 2026 18:51:14 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Tue, 01 Dec 2026 18:51:14 GMT
USER 1000
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3774b773d7ab206c4cc50a107f4048ebba7c6e1be5dce8f190e0033f038977b`  
		Last Modified: Tue, 01 Dec 2026 18:52:23 GMT  
		Size: 19.3 MB (19311137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0474b2a7c5f8908a096165e2c6727da303d405bf7e0cace4273ddb73601c7af1`  
		Last Modified: Tue, 01 Dec 2026 18:52:32 GMT  
		Size: 467.3 MB (467288857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b5dcc704b3d430256e9b51d60992fe46a60eb9ce306b204ecbe5ec4f02876c0`  
		Last Modified: Tue, 01 Dec 2026 18:52:22 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3ea33df2ade9be6cd12ed2147bca755109186a661179afebf242c113eccf2d`  
		Last Modified: Tue, 01 Dec 2026 18:52:23 GMT  
		Size: 16.5 MB (16460492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914d5260d53f1e95eb2b7bd45387a2efe3d9e7a0e75c259420dcd457f49e7c69`  
		Last Modified: Tue, 01 Dec 2026 18:52:24 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71837fc9c0ca8d8f0baef816d1c4533eaf41c40b86d7ff8584153d25758467cf`  
		Last Modified: Tue, 01 Dec 2026 18:52:25 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:943ea3a8cfb2ac9ddf04556357d0e0657b0c8fedd048b77b87e0ca97deac5e2d`  
		Last Modified: Tue, 01 Dec 2026 18:52:25 GMT  
		Size: 393.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:febaf1536d757219a276e1e99599ad1b772865355286203af13c6df70195a56f`  
		Last Modified: Tue, 01 Dec 2026 18:52:25 GMT  
		Size: 4.9 KB (4927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4599f52e08a2be68f8e384c92e58571c8259837da4e0867dfe3cd10814e2333`  
		Last Modified: Tue, 01 Dec 2026 18:52:26 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a54f0ad5278b3b2c27efe76dfbb0204f14e59618f87ed59e906c253fb40806`  
		Last Modified: Tue, 01 Dec 2026 18:52:26 GMT  
		Size: 74.5 KB (74524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e46057060c20f72ec9a7c00787246992d9a395171bc0d9f03f5e3891bb6895a`  
		Last Modified: Tue, 01 Dec 2026 18:52:26 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04376e4bb8af4b804d300aa17b1a0152b6c4e2ac69ec72ed54c6b09c48bcd9b9`  
		Last Modified: Tue, 01 Dec 2026 18:52:28 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:cf3b122d0903da80d893de7bef8fbc567d370a7cc4615c1d3ccd3287e1a8ffcc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5682255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8eba42d9ae7bb0e80a57aaa318978280405034e80c3b6a1b58ba26f10a4bbf5`

```dockerfile
```

-	Layers:
	-	`sha256:d0a4cd21dd510b23e3367f1067b83162bb512c88d373c38b6d5e23aee1d395d2`  
		Last Modified: Tue, 01 Dec 2026 18:52:23 GMT  
		Size: 5.6 MB (5639022 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93765253438634790fddbb0f364f36e604b11fde59e8f3f932eee7514dd8e60d`  
		Last Modified: Tue, 01 Dec 2026 18:52:22 GMT  
		Size: 43.2 KB (43233 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.4.10` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:a993fc8bccca1364742000ecdfb6d59a88b4ef29016d1df1dadcef9663a2a417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **554.7 MB (554747865 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ac0bfaf65ddf0a50881fc472fa870397c8f8af3d46adf8fcc0aa5e6d1ffd2fe`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Tue, 01 Dec 2026 18:40:28 GMT
EXPOSE map[5601/tcp:{}]
# Tue, 01 Dec 2026 18:40:28 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:48:30 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Tue, 01 Dec 2026 18:48:31 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:48:31 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Tue, 01 Dec 2026 18:48:31 GMT
RUN fc-cache -v # buildkit
# Tue, 01 Dec 2026 18:48:31 GMT
WORKDIR /usr/share/kibana
# Tue, 01 Dec 2026 18:48:32 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Tue, 01 Dec 2026 18:48:32 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:48:32 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:48:32 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Tue, 01 Dec 2026 18:48:32 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:48:33 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Tue, 01 Dec 2026 18:48:34 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Tue, 01 Dec 2026 18:48:34 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Tue, 01 Dec 2026 18:48:34 GMT
LABEL org.label-schema.build-date=2026-11-19T17:10:22.463Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T17:10:22.463Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=a92eb90f4906ca1b8aaa355fa3d7fb242acc36ef org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Tue, 01 Dec 2026 18:48:34 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Tue, 01 Dec 2026 18:48:34 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:48:34 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Tue, 01 Dec 2026 18:48:34 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Tue, 01 Dec 2026 18:48:34 GMT
USER 1000
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8a911049374953f3bb921b89446010741f489d125078226ce0abc9cfae6f334`  
		Last Modified: Tue, 01 Dec 2026 18:49:56 GMT  
		Size: 19.3 MB (19262642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f826242d2ecda634efc51ab0e9860ee2f80f23f3bc554a4f5aacc084cb1c9018`  
		Last Modified: Tue, 01 Dec 2026 18:50:03 GMT  
		Size: 480.2 MB (480234221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42479a83cf8b50823b94121fe36da6bcdf915ad250d19138d7895626a52bcb36`  
		Last Modified: Tue, 01 Dec 2026 18:49:54 GMT  
		Size: 9.1 KB (9096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae2d7e1e86041155f42f94823654ec7c6cb38e16d430ac9c09859a3b116fd3d3`  
		Last Modified: Tue, 01 Dec 2026 18:49:55 GMT  
		Size: 16.5 MB (16460484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:508a58f9418aed789db4341aad58b3caf74d4ed520fc9ef672127271448cc2fc`  
		Last Modified: Tue, 01 Dec 2026 18:49:56 GMT  
		Size: 5.2 KB (5222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02bcaac41461f634d770cb46d331125d46cb7dd57961a6803bee04910c767f9b`  
		Last Modified: Tue, 01 Dec 2026 18:49:57 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4cc59cb464049482b11f1cb0a888e59f58f59e1452e951d4f0de5e7c626621f`  
		Last Modified: Tue, 01 Dec 2026 18:49:57 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:109973ff8e7c753aed408ebf404a13597afb3d60f5222b305b27d77e58957715`  
		Last Modified: Tue, 01 Dec 2026 18:49:57 GMT  
		Size: 4.9 KB (4926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc519c34a4adca31ae1112768323098ff49128b53d5b805ca2ab40adaee07614`  
		Last Modified: Tue, 01 Dec 2026 18:49:58 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:913f01ccc998415a23585c0c922147c29ea6512f7aaa35fe63f0b38e9db70dbc`  
		Last Modified: Tue, 01 Dec 2026 18:49:58 GMT  
		Size: 73.4 KB (73448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e697b8ee562f1b6976483d1435f2a8c2236b36c5c017c6b82dccca31ab849a38`  
		Last Modified: Tue, 01 Dec 2026 18:49:58 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:850fd747eafd41b99208c84f9b580f440e4fd5bba1f4cddf7a26141e6822a4d2`  
		Last Modified: Tue, 01 Dec 2026 18:49:59 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.4.10` - unknown; unknown

```console
$ docker pull kibana@sha256:7fd7fb2bda85983440ab6c711029622da133b133ad87db9b41b075d511e5da1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5679401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b7b09cd59024999685397f5f0de918f44a56bbd16056c3d33cd2d5730d96014`

```dockerfile
```

-	Layers:
	-	`sha256:e6e602afd72813900af264ae8397bc501a66b32fdd7ab4f1eeebefbb0b18e000`  
		Last Modified: Tue, 01 Dec 2026 18:49:55 GMT  
		Size: 5.6 MB (5635912 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:895678959bbee8834ccdc87aafe740c207913590e8d1d2e4455232242e1af006`  
		Last Modified: Tue, 01 Dec 2026 18:49:54 GMT  
		Size: 43.5 KB (43489 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.7`

```console
$ docker pull kibana@sha256:d275e73ca7daaf7157f38896851476e45197bd53386441f716403b06aa025344
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.7` - linux; amd64

```console
$ docker pull kibana@sha256:ae40da726400d07eddcc85bfe9295bac7823efc663a15cc1c88962f148c86647
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **532.4 MB (532400219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a86d6b5e0b0b0450fba34d6b30fb4f292abcf334cb0922d1c5641a677f31bfec`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Tue, 01 Dec 2026 18:42:22 GMT
EXPOSE map[5601/tcp:{}]
# Tue, 01 Dec 2026 18:42:22 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:50:21 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Tue, 01 Dec 2026 18:50:22 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:50:22 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Tue, 01 Dec 2026 18:50:22 GMT
RUN fc-cache -v # buildkit
# Tue, 01 Dec 2026 18:50:22 GMT
WORKDIR /usr/share/kibana
# Tue, 01 Dec 2026 18:50:22 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Tue, 01 Dec 2026 18:50:22 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:50:22 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:50:22 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Tue, 01 Dec 2026 18:50:22 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:50:23 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Tue, 01 Dec 2026 18:50:24 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Tue, 01 Dec 2026 18:50:24 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Tue, 01 Dec 2026 18:50:24 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Tue, 01 Dec 2026 18:50:24 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Tue, 01 Dec 2026 18:50:24 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:50:24 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Tue, 01 Dec 2026 18:50:24 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Tue, 01 Dec 2026 18:50:24 GMT
USER 1000
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e1acfcf97ab80125d68e1f5d660da1f443d6ba74ff0ccc3eea7bd0a4c904e9d`  
		Last Modified: Tue, 01 Dec 2026 18:51:36 GMT  
		Size: 19.3 MB (19311083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6302ed029d8f51f0732bcdc60b2708f03535e868e16e71a342ab510abf51dc7`  
		Last Modified: Tue, 01 Dec 2026 18:51:43 GMT  
		Size: 455.9 MB (455865744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b683fa6d4735fa49322324bf5aa96de2efc81ca8abf3a351bab4d7ab3a82f750`  
		Last Modified: Tue, 01 Dec 2026 18:51:35 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cc15ba72b5f378746b4d2d12cde10e15c718c10611f22dcde7910267da2475d`  
		Last Modified: Tue, 01 Dec 2026 18:51:36 GMT  
		Size: 16.5 MB (16460476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8998b7712d2b148c1eeefbc3db69a907ef36707e28be044fe9842bae04857c17`  
		Last Modified: Tue, 01 Dec 2026 18:51:36 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d5d532f125398a24eee6be3d94508beee03efc2dc4f95010dd3ef45192a5f9`  
		Last Modified: Tue, 01 Dec 2026 18:51:37 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e22f11170f6694d4af7e497ae8ede58ff5983d5dce72f2772153d713f4cca27`  
		Last Modified: Tue, 01 Dec 2026 18:51:37 GMT  
		Size: 393.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530ce6a9bac4e1588a65d92b334e40d7ae12ecf10a65ed463c201da0a9907dda`  
		Last Modified: Tue, 01 Dec 2026 18:51:37 GMT  
		Size: 5.0 KB (5005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90cd1c633f6e9fbb3faf2e79daeb91264dfc4576e9c9545fa50187e3574e982a`  
		Last Modified: Tue, 01 Dec 2026 18:51:38 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73caf787a2c1e903ee4fa5579b405ecb46b1055f34fc749bcf15d314a7bd55b4`  
		Last Modified: Tue, 01 Dec 2026 18:51:38 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f35b84003163687ae26774618c25786a14905aada2c970837a66ff32d26248f`  
		Last Modified: Tue, 01 Dec 2026 18:51:38 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72ae5033668a597df75547667d2c6bc400917e90e7daf8e9e0256a6be39befdc`  
		Last Modified: Tue, 01 Dec 2026 18:51:39 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:d0a4d5877eb2b8121772ecdeb619b9845a14ce4a1eb9590a110de7175e7f0136
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5832671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a896040f4dc80abad40ed53e230f68b2c154ae030815bfd42b32a2d4cc69a55`

```dockerfile
```

-	Layers:
	-	`sha256:393e75c78d0347dd8d815ec7ebc3d020040e08893a4e3c8b1e6d9897e99944ce`  
		Last Modified: Tue, 01 Dec 2026 18:51:35 GMT  
		Size: 5.8 MB (5789446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78d562ebac797e48252a28064fe9f9bc467f6ef47f527e6e22cd6ba322ac5827`  
		Last Modified: Tue, 01 Dec 2026 18:51:34 GMT  
		Size: 43.2 KB (43225 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.7` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:e4759d9878549177c41983dea76097fef76643fcb3b483950bdf45bfd0fe5e1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **543.3 MB (543286892 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b78bfcc452098a82a26d3213f056e24c127cee845ddb595058978f3597e6dc1`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Tue, 01 Dec 2026 18:42:06 GMT
EXPOSE map[5601/tcp:{}]
# Tue, 01 Dec 2026 18:42:06 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:48:10 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Tue, 01 Dec 2026 18:48:11 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:48:11 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Tue, 01 Dec 2026 18:48:11 GMT
RUN fc-cache -v # buildkit
# Tue, 01 Dec 2026 18:48:11 GMT
WORKDIR /usr/share/kibana
# Tue, 01 Dec 2026 18:48:11 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Tue, 01 Dec 2026 18:48:11 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:48:11 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:48:11 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Tue, 01 Dec 2026 18:48:11 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:48:12 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Tue, 01 Dec 2026 18:48:13 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Tue, 01 Dec 2026 18:48:13 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Tue, 01 Dec 2026 18:48:13 GMT
LABEL org.label-schema.build-date=2026-11-18T23:19:31.569Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=283a70653526f064a884a69eb87ed6f1903a61f5 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-18T23:19:31.569Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=283a70653526f064a884a69eb87ed6f1903a61f5 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Tue, 01 Dec 2026 18:48:13 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Tue, 01 Dec 2026 18:48:13 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:48:13 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Tue, 01 Dec 2026 18:48:13 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Tue, 01 Dec 2026 18:48:13 GMT
USER 1000
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3e1a2f799d8743e69e73c839e4ce7739e481432cc579e4ec1ea07b2d7c2f1f7`  
		Last Modified: Tue, 01 Dec 2026 18:49:29 GMT  
		Size: 19.3 MB (19262485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bffa56fdd929085b71bb8215526cec31ad6009b8c4f25c81dd40a499f837f6bc`  
		Last Modified: Tue, 01 Dec 2026 18:49:52 GMT  
		Size: 468.8 MB (468773335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1be8cc363a6c0868a4525e95e47bcb61043e49f42a498aa6c2e6ed9ae4decac8`  
		Last Modified: Tue, 01 Dec 2026 18:49:28 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbe32dd8d5f1ba4594cb6df496442a52845d07822e3db04beb2e7c3cab0fabab`  
		Last Modified: Tue, 01 Dec 2026 18:49:29 GMT  
		Size: 16.5 MB (16460475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:883c4c15d1c482cb6200af808198440e16dc6deea9ef21aced8241e6a90fb096`  
		Last Modified: Tue, 01 Dec 2026 18:49:29 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:457f7ade0841e650ee3f9a0c311be82a73a9164eeb23744be525849e5808feec`  
		Last Modified: Tue, 01 Dec 2026 18:49:31 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e995424c4c212dcff27ad6a274348f1ab84329dc8f0c1a74424204dd6511b61e`  
		Last Modified: Tue, 01 Dec 2026 18:49:31 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01407ffbf98d13cb11f48a3a191871f2fc42e12d0e34ee1b44b8cc8ad4b50f40`  
		Last Modified: Tue, 01 Dec 2026 18:49:31 GMT  
		Size: 5.0 KB (5006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad51c5072d54145d7c0b75f2e62b2edf038c4a90458e989541247af069b6801e`  
		Last Modified: Tue, 01 Dec 2026 18:49:32 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89ca0e0784917c7ffed9a63402475733c01f5aba9a393333c1df4ee3f9b5babe`  
		Last Modified: Tue, 01 Dec 2026 18:49:32 GMT  
		Size: 73.4 KB (73448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85221a359aecea84afd4d0f7896a9dfca0ce6f824e91a0db4dc241713e504de4`  
		Last Modified: Tue, 01 Dec 2026 18:49:32 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b0f6cd1da1a10f530cacab67f5daa8bcaab4abcbbc6044a572ad626d3fbf0bd`  
		Last Modified: Tue, 01 Dec 2026 18:49:34 GMT  
		Size: 1.7 KB (1709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.7` - unknown; unknown

```console
$ docker pull kibana@sha256:99571addc128f7f711b4f83677a940f860941ac69521b4f694763ef72ab80022
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5829819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0f760e33c52a2c94121007bc95f16f1d05325e253de395d95e2dd540a8efeac`

```dockerfile
```

-	Layers:
	-	`sha256:c3960290881ecca8e1d482fb236dd660c19dc7a6630c33c457c63755c934ee09`  
		Last Modified: Tue, 01 Dec 2026 18:49:28 GMT  
		Size: 5.8 MB (5786336 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e23c74fb7670e2ac3013ed16f692b2f97797a6eef210d827507a7bff838d8f80`  
		Last Modified: Tue, 01 Dec 2026 18:49:28 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
