<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.26`](#kibana81926)
-	[`kibana:9.5.8`](#kibana958)
-	[`kibana:9.6.0`](#kibana960)

## `kibana:8.19.26`

```console
$ docker pull kibana@sha256:e991bb0fd8dc05630fa4436c551a4db83512683a6724384a2c2b0c0a69a824a0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:8.19.26` - linux; amd64

```console
$ docker pull kibana@sha256:aa59fd3442935e6960762d1ed71b5a56e9124470f318d8acb5ad6532b4e86aa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **454.9 MB (454880485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfbfb5a10ec212aa93ece2a92c155799381d3cc0f3384851a7321cb9d8e4533d`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 16 Dec 2026 02:44:17 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 16 Dec 2026 02:44:17 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
RUN fc-cache -v # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
WORKDIR /usr/share/kibana
# Wed, 16 Dec 2026 02:52:08 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 16 Dec 2026 02:52:08 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:52:08 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 16 Dec 2026 02:52:08 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:52:09 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 16 Dec 2026 02:52:10 GMT
LABEL org.label-schema.build-date=2026-11-19T01:08:25.034Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=0baf8aa34687497ca0b63168a93c358fc405bd59 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T01:08:25.034Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=0baf8aa34687497ca0b63168a93c358fc405bd59 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 16 Dec 2026 02:52:10 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 16 Dec 2026 02:52:10 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 16 Dec 2026 02:52:10 GMT
USER 1000
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2291fc3d5eb597bfea731952f62688077cf744ceb61c17e4e64351f190e60c4e`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 9.4 MB (9416664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:106c60688628cec5b644aa412fd5710bbf1677fea5d4c7e7a6553922bff28fdf`  
		Last Modified: Wed, 16 Dec 2026 02:53:30 GMT  
		Size: 399.0 MB (399024020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbd3693aaebe13488a1cd62b0fba1a0903b11d203f8919c91208176220ddc6f7`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76177ad678c96f39a5d5cd32c731088cc7661bd2ab9ffbfd4df5e88c4de5927f`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 16.5 MB (16460482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1d3675d32f2d668a79b05853979909cc63f443e6f8a5bb3b5c42bed9989c1f`  
		Last Modified: Wed, 16 Dec 2026 02:53:24 GMT  
		Size: 5.2 KB (5236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81120f2615a545745b33baf25dd71fd03b03c4bbbaa46032f80ffe50e1eaf337`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a562727bd081f935016c84caa9de0ca125383925bfe1bdcfc762242cd9b9d4de`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8716319b5392572b709b4642d470d4511467e4d4e1e0b9ef8fdf2c3563dcb7a`  
		Last Modified: Wed, 16 Dec 2026 02:53:25 GMT  
		Size: 4.8 KB (4816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20794e027043baea355a0bc3a6ceb65b8c42fb3d917d408479ecd0ab250ea7da`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecef01838850fd5e3f5ea30802ee802f1d0a9525f7c1f7bc12a859a5c7589f31`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 161.7 KB (161734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f76ad86e32b3bc5fa51d8173a8137f246f7f2288cccebd65b0a8b58d7a02904d`  
		Last Modified: Wed, 16 Dec 2026 02:53:26 GMT  
		Size: 1.2 KB (1223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.26` - unknown; unknown

```console
$ docker pull kibana@sha256:0ebe203bad9810a18b416a69dcd424e3d1af419a1f69e1b768bb52020e634469
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (4951187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:223f096f1d4a42e7ab77dbbd4b7850c951295c0b072d7e9991b13127e10ddeed`

```dockerfile
```

-	Layers:
	-	`sha256:56b0aa051419933eecee806ae41da01b9aab90fd2d3c5d16e289e138563e53a0`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 4.9 MB (4910272 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:124a9023439d4b4efcc6af4caa1767e3c1b832a6b75b714bc65f7e58e7033d6d`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 40.9 KB (40915 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:8.19.26` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:2fa5139a050bef217b55ad6b8257b6229f4278e669fcdd3420cef69deac97d1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **467.0 MB (466982099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:856502bdeda605e511d120be42b63675a7094612e235d350cef53b96a4f2c635`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Wed, 16 Dec 2026 02:45:29 GMT
EXPOSE map[5601/tcp:{}]
# Wed, 16 Dec 2026 02:45:29 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:51:50 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Wed, 16 Dec 2026 02:51:50 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 16 Dec 2026 02:51:50 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Wed, 16 Dec 2026 02:51:50 GMT
RUN fc-cache -v # buildkit
# Wed, 16 Dec 2026 02:51:50 GMT
WORKDIR /usr/share/kibana
# Wed, 16 Dec 2026 02:51:50 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Wed, 16 Dec 2026 02:51:50 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 16 Dec 2026 02:51:50 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:51:51 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Wed, 16 Dec 2026 02:51:51 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:51:51 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Wed, 16 Dec 2026 02:51:52 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Wed, 16 Dec 2026 02:51:52 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Wed, 16 Dec 2026 02:51:52 GMT
LABEL org.label-schema.build-date=2026-11-19T01:08:25.034Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=0baf8aa34687497ca0b63168a93c358fc405bd59 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T01:08:25.034Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=0baf8aa34687497ca0b63168a93c358fc405bd59 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 16 Dec 2026 02:51:52 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Wed, 16 Dec 2026 02:51:52 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Wed, 16 Dec 2026 02:51:52 GMT
USER 1000
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b5bd05cf2789c42a0fdc8206f2dbba29ce7728a967189162260f604529040b`  
		Last Modified: Wed, 16 Dec 2026 02:53:21 GMT  
		Size: 9.4 MB (9431441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d868ad788001af854e51bd07582d1f2aaa66d8598b4fc4dde1587c8c51487b3`  
		Last Modified: Wed, 16 Dec 2026 02:53:28 GMT  
		Size: 411.9 MB (411942852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aea36cf4df1f11c11ec43a25db2bd876f819b5b4c74d65ad127697e516e25a4c`  
		Last Modified: Wed, 16 Dec 2026 02:53:20 GMT  
		Size: 9.1 KB (9097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:190af8a9dc36ce5fa4e1fa4b9808f76b15e3b6cbba9fc2cf4d9bc77608d2951d`  
		Last Modified: Wed, 16 Dec 2026 02:53:21 GMT  
		Size: 16.5 MB (16460488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd038e6225f4a340a08d257ea3d1ab2da14dfac89eb178d76e92927a508f734c`  
		Last Modified: Wed, 16 Dec 2026 02:53:21 GMT  
		Size: 5.2 KB (5244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26686503a2cdc5437c4f301facb8f7c4dd0781b6c9c6234afb97b5b09401ae4`  
		Last Modified: Wed, 16 Dec 2026 02:53:22 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:054137107cb34790291650dbc6e86859b5e4e1e49a165f0e182dab3dbb04aa81`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3630e24ff3929a42c9b4c5f4f4822f9142635aac94fa6539d155e675e7e33f6`  
		Last Modified: Wed, 16 Dec 2026 02:53:23 GMT  
		Size: 4.8 KB (4819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b29f2d06039f11c735033a1bf1b3c52e2e701b1016167f1364c1292cde79da7`  
		Last Modified: Wed, 16 Dec 2026 02:53:24 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c958c42780f634663cee63feaa8099612856e08c52c9a304377c817a75287902`  
		Last Modified: Wed, 16 Dec 2026 02:53:24 GMT  
		Size: 158.3 KB (158262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93539f77a42d453a41b1fbfe8c7240b65eee671fbfd462f0904b3d30666bbc77`  
		Last Modified: Wed, 16 Dec 2026 02:53:24 GMT  
		Size: 1.2 KB (1221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.26` - unknown; unknown

```console
$ docker pull kibana@sha256:fc0577faccb452e181f906f54e283d921f3733b2e7eed58d404f1e97ad17ad3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (4952499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa130bbfd8aac02ed2705b630e170131f1f3a4ff7ee549d1e85d10970cb8cce1`

```dockerfile
```

-	Layers:
	-	`sha256:0df17d49fc3bd2e567ca7c0f7ac296853d0e3839f269e690e43656369163e0f3`  
		Last Modified: Wed, 16 Dec 2026 02:53:21 GMT  
		Size: 4.9 MB (4911336 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c71080de302a527e8fce298c87b447326000cc9d16b7f26e5105dc4651df60`  
		Last Modified: Wed, 16 Dec 2026 02:53:20 GMT  
		Size: 41.2 KB (41163 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.8`

```console
$ docker pull kibana@sha256:481b5db45aa27b36f76680b7c7c3438c88a097773cb999790bfb70f59e3e7e41
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.8` - linux; amd64

```console
$ docker pull kibana@sha256:425acc5c4e378a333cc21182a9f54f601a7d0d3f28459572b42549bd7bfa56c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **540.5 MB (540491211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a2bb42b51c84b769915299003867a587946d1f5d80cf7f56753fc1b0804cdee`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 18 Dec 2026 21:29:39 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 18 Dec 2026 21:29:39 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:37:42 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 18 Dec 2026 21:37:43 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:37:43 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 18 Dec 2026 21:37:43 GMT
RUN fc-cache -v # buildkit
# Fri, 18 Dec 2026 21:37:43 GMT
WORKDIR /usr/share/kibana
# Fri, 18 Dec 2026 21:37:43 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 18 Dec 2026 21:37:43 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:37:43 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:37:43 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 18 Dec 2026 21:37:43 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:37:44 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 18 Dec 2026 21:37:45 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 18 Dec 2026 21:37:45 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 18 Dec 2026 21:37:45 GMT
LABEL org.label-schema.build-date=2026-12-09T21:19:42.146Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=fd62fb58f806a63e30797710d4332b14763ee52f org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T21:19:42.146Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=fd62fb58f806a63e30797710d4332b14763ee52f org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Fri, 18 Dec 2026 21:37:45 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 18 Dec 2026 21:37:45 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:37:45 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 18 Dec 2026 21:37:45 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 18 Dec 2026 21:37:45 GMT
USER 1000
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e197a0483258cdae8b255efad73f46a923e7a855c57c20720348e5425f695321`  
		Last Modified: Fri, 18 Dec 2026 21:39:24 GMT  
		Size: 19.3 MB (19326041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7949a64e7652306f5f2ea668bf83f313559646bf53b6b408020873ea5ba50f`  
		Last Modified: Fri, 18 Dec 2026 21:39:32 GMT  
		Size: 464.0 MB (463977387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16d1098a4b46a30bf2eb05cc302337ebd923d962ce9ec9797191d7e408ac6c8d`  
		Last Modified: Fri, 18 Dec 2026 21:39:23 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44c475ded02338620c6b65142af1bb9b997618eb17465f3aa757b2be9b92a80d`  
		Last Modified: Fri, 18 Dec 2026 21:39:24 GMT  
		Size: 16.5 MB (16460489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04ccf5d6be445c8ef87e45275b46a3cc2343a62e5c3fb85309ba8f78db16f610`  
		Last Modified: Fri, 18 Dec 2026 21:39:24 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56ed7e6405b82f3481d91cff0481d9dca012efca0339ace7ee98080bbf9c953`  
		Last Modified: Fri, 18 Dec 2026 21:39:26 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:824d0a2060c07bf7aa54dd565a39a90531696ff1dd30f20618cbb087d7cf21ca`  
		Last Modified: Fri, 18 Dec 2026 21:39:26 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1f67bd5b5c6825c12210ebf1ca6fc0b5c4da2a1df36ffdc6faf0302639ced0`  
		Last Modified: Fri, 18 Dec 2026 21:39:26 GMT  
		Size: 5.0 KB (5012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79f8e30e976c7c97e2accc8151398f32e1f5f112aea7b974edac76834de2e18e`  
		Last Modified: Fri, 18 Dec 2026 21:39:27 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce2af2ec8be3d8f0cb7008dbfd6f6c3b96f4306d7f0bdacbf9638d0cd791739`  
		Last Modified: Fri, 18 Dec 2026 21:39:27 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6343a03656ccb891a9a393fd196cf89a03fcd4fd0c34b7770dacdd0fef3eb6f3`  
		Last Modified: Fri, 18 Dec 2026 21:39:27 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af1362ef2a7ef75e58223c30bc4595ce63e1d5588712a3d77bd010c7440646e6`  
		Last Modified: Fri, 18 Dec 2026 21:39:28 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.8` - unknown; unknown

```console
$ docker pull kibana@sha256:412d56f3ffdb8a18cac8491d24ee718dc9844eb6e60e032ee00c0b0776459db4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6154050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:545196547af0aabd6af307e35816a2501db500ad5f86142aaed764df35e09172`

```dockerfile
```

-	Layers:
	-	`sha256:6714647f9854ee5d997875c38ea91032cf509ed1cb4afb8764409c6c2cb898b4`  
		Last Modified: Fri, 18 Dec 2026 21:39:24 GMT  
		Size: 6.1 MB (6110824 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:963fade02ab18b67b9f80cd56aa5e7a98b5b52df9a39c1e6f361c31f877c6e0a`  
		Last Modified: Fri, 18 Dec 2026 21:39:23 GMT  
		Size: 43.2 KB (43226 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.8` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:5abd739b8600bc07a6021670e8814e6f767c2e63fc914d0febef8fed169eea7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **551.4 MB (551384416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:835cd5d01565b33677c3d684ff048d66a1a46c64fccf9d62095a58012aea6669`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 18 Dec 2026 21:28:42 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 18 Dec 2026 21:28:42 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:34:47 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 18 Dec 2026 21:34:48 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:34:48 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 18 Dec 2026 21:34:48 GMT
RUN fc-cache -v # buildkit
# Fri, 18 Dec 2026 21:34:48 GMT
WORKDIR /usr/share/kibana
# Fri, 18 Dec 2026 21:34:48 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 18 Dec 2026 21:34:48 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:34:48 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:34:48 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 18 Dec 2026 21:34:48 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:34:49 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 18 Dec 2026 21:34:50 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 18 Dec 2026 21:34:50 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 18 Dec 2026 21:34:50 GMT
LABEL org.label-schema.build-date=2026-12-09T21:19:42.146Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=fd62fb58f806a63e30797710d4332b14763ee52f org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T21:19:42.146Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=fd62fb58f806a63e30797710d4332b14763ee52f org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Fri, 18 Dec 2026 21:34:50 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 18 Dec 2026 21:34:50 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:34:50 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 18 Dec 2026 21:34:50 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 18 Dec 2026 21:34:50 GMT
USER 1000
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a7a2dba1137502e899626d5dec7ffcbebaac6830aa13e1f5bf34655a76617bf`  
		Last Modified: Fri, 18 Dec 2026 21:36:47 GMT  
		Size: 19.3 MB (19268123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3a73c0d67d05986a458cf9652c4ed240fe3a4d4a7a89e6c8885481db8ed73a9`  
		Last Modified: Fri, 18 Dec 2026 21:36:55 GMT  
		Size: 476.8 MB (476809471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86c02935926d3e7f1ee7958330510bb2d4456f7d67fbaf89584795e3a84e1593`  
		Last Modified: Fri, 18 Dec 2026 21:36:46 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22fed94df07e36a247bcafb4762337e54bc0eded715a81a0f680d8b415e6d84a`  
		Last Modified: Fri, 18 Dec 2026 21:36:47 GMT  
		Size: 16.5 MB (16460484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f3c885ae718d231fc2e99014dbebad207aa7a311078eee652d5b78f64838361`  
		Last Modified: Fri, 18 Dec 2026 21:36:47 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0798df6c1004962f02ce2241e6a79f0f3a4a3ca72b29a3a9919a1dfdcd586f2`  
		Last Modified: Fri, 18 Dec 2026 21:36:48 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a808609ce04a92d12451a4c01f2b1d7602fdb30e4b4f8bcf08932fe04f82138`  
		Last Modified: Fri, 18 Dec 2026 21:36:48 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c8442733cdfaec548d81dc61aac2bc3ead3455dca0e2e0afeee1187fab59608`  
		Last Modified: Fri, 18 Dec 2026 21:36:48 GMT  
		Size: 5.0 KB (5012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a72776465b12671661d2448c50c86c0ccc888e9261713235b1dcc79125902d1`  
		Last Modified: Fri, 18 Dec 2026 21:36:50 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f495055bcc7630a74d8784437f6fdfa9c2416418f45ccb18c8cb8c1b372b6591`  
		Last Modified: Fri, 18 Dec 2026 21:36:50 GMT  
		Size: 73.5 KB (73450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99025de9fd9cea4468799a3f076f7f4d1179205ddb11c2f0c1de08663fd37ed9`  
		Last Modified: Fri, 18 Dec 2026 21:36:50 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbccb91e820cfbc761357093a9fc44b96c555ee9a9792eb4fa893e9b98832f7c`  
		Last Modified: Fri, 18 Dec 2026 21:36:51 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.8` - unknown; unknown

```console
$ docker pull kibana@sha256:2ef3b08870e95d43c586f255394996c00daefba9d97f026785c75bb6194ffe19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6150285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80690839a0604dfc09be05549dafa1e7d8602d4ef1d8efd3621007ae31a2db36`

```dockerfile
```

-	Layers:
	-	`sha256:d3f3d67b8c6647ea2519b3d66a570271639b08bf3a3cb8ff1e530ef98ab705f8`  
		Last Modified: Fri, 18 Dec 2026 21:36:46 GMT  
		Size: 6.1 MB (6106802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3bb24c44e06f4fbf97ef9ab6f59a2b0f9e2223a7f7d412d45dd0d33701d9270`  
		Last Modified: Fri, 18 Dec 2026 21:36:46 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.6.0`

```console
$ docker pull kibana@sha256:e243c8ad2445310f1c369671a72545550a73461d36f1b32d37bb7b812c656104
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.6.0` - linux; amd64

```console
$ docker pull kibana@sha256:a990b6fe9f50f0ca4771e3e4964750990d8beb2c4dc0d6fa18d55fc77d2c9554
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **556.3 MB (556321450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e451bebc37a7cec8394bcba23c96bf4c8ca2cf3383ada869fb0db73320af9fd1`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 18 Dec 2026 21:29:47 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 18 Dec 2026 21:29:47 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:38:19 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 18 Dec 2026 21:38:19 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
RUN fc-cache -v # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
WORKDIR /usr/share/kibana
# Fri, 18 Dec 2026 21:38:20 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:38:20 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:38:20 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
LABEL org.label-schema.build-date=2026-12-01T17:33:44.534Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=7cd2c77d4e30b20bab895da66b523614d1df4931 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T17:33:44.534Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=7cd2c77d4e30b20bab895da66b523614d1df4931 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:38:21 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 18 Dec 2026 21:38:22 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:38:22 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 18 Dec 2026 21:38:22 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 18 Dec 2026 21:38:22 GMT
USER 1000
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cbf74f90cceed30a84786960dcbd14ea9cb270e497ca55a9874653c26241219`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 19.3 MB (19326047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aa84711409e3d21317e1210596683d6cbbc1262f08d90d30adffcbf68730526`  
		Last Modified: Fri, 18 Dec 2026 21:40:24 GMT  
		Size: 479.8 MB (479807504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a75f6446202a8e479bad5ce0509237fe56a991e027b744ebda26ca5b9abc9bbf`  
		Last Modified: Fri, 18 Dec 2026 21:40:14 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85c68a78153443571e204b0d00d79e805d93432e7aee7eb5f6812fa45fcc899d`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 16.5 MB (16460488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e55d91a37b2d5bcbe5ce315ef1929cd2c633d73b7e80aa8eb695a88b5259563a`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08e0784f46de32f4df724144a4e03cc81f2d5898921d247dd68b6dbb6995e932`  
		Last Modified: Fri, 18 Dec 2026 21:40:17 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cad7e830f6206042b2394baf2c90142bab83058d22bb4accc344012f927d1150`  
		Last Modified: Fri, 18 Dec 2026 21:40:16 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60fe4ee5b7e771a9973129f5708284472db4c6e210ff66905dabd6b87cffd690`  
		Last Modified: Fri, 18 Dec 2026 21:40:17 GMT  
		Size: 5.1 KB (5136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19b0f19b36baca7d54bee8066dab777f18c26997f2225b39eca95794769d9ec3`  
		Last Modified: Fri, 18 Dec 2026 21:40:18 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24663a37181bb15eea9f0861c6e857b667344c8fcfff236ac0001e6e9ab65387`  
		Last Modified: Fri, 18 Dec 2026 21:40:18 GMT  
		Size: 74.5 KB (74523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c22b4625ca43e8b9e8f19994f2fd41d160fcdae0c19a44f7cb270c962ebcb9`  
		Last Modified: Fri, 18 Dec 2026 21:40:18 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00bdefe0adcf9032af45ed0ec62d5073d722ec89a9d7718d31304c4049d8aea`  
		Last Modified: Fri, 18 Dec 2026 21:40:19 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.6.0` - unknown; unknown

```console
$ docker pull kibana@sha256:08f09b91c436e2e55435401753e5afc0b763ff359c3b0d5f5797d67e0f07f6cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6169096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40297e58f5096c74402daea26fb7825e9b77916fdf0ef158ee92fe2357933e90`

```dockerfile
```

-	Layers:
	-	`sha256:5f1707b9a2e3eacc66f20a3cd73f75ce9afb2d4d7b291c27d18d08e01851a4bc`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 6.1 MB (6125870 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c155c9234fc83a51c8e3966233c4ec30933aca066729ad626a8ed7220ff30ef2`  
		Last Modified: Fri, 18 Dec 2026 21:40:14 GMT  
		Size: 43.2 KB (43226 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.6.0` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:ab8a0c81291c56c419ccbfc592b8bde8f73fe35391cb911a6967869b575e73e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **567.1 MB (567062663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dae9223509155e54db1f3e993f24ab70335863978b8064139a5206681803c1d`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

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
# Fri, 18 Dec 2026 21:28:46 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 18 Dec 2026 21:28:46 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:35:47 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
RUN fc-cache -v # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
WORKDIR /usr/share/kibana
# Fri, 18 Dec 2026 21:35:48 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:35:48 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:35:48 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:35:49 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
LABEL org.label-schema.build-date=2026-12-01T17:33:44.534Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=7cd2c77d4e30b20bab895da66b523614d1df4931 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T17:33:44.534Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=7cd2c77d4e30b20bab895da66b523614d1df4931 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:35:50 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 18 Dec 2026 21:35:50 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 18 Dec 2026 21:35:50 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 18 Dec 2026 21:35:50 GMT
USER 1000
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c45ce5cae9a2ea77ed35836cce71f7fcf405dcfddfd8df5768fedf7e0480a163`  
		Last Modified: Fri, 18 Dec 2026 21:37:56 GMT  
		Size: 19.3 MB (19268122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b951af4a091b1d1f2cfe73c37d57e5046afa54572f5ac76cbcab07c1ddec32e8`  
		Last Modified: Fri, 18 Dec 2026 21:38:04 GMT  
		Size: 492.5 MB (492487590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47fff70a9d3f16953a984ddc8c7dcdfcff5404e879556a407ddad2410135f6d1`  
		Last Modified: Fri, 18 Dec 2026 21:37:55 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e00a1657bd616914f9b62864085f729825c10ba20d7d5efca02a8a9817b562`  
		Last Modified: Fri, 18 Dec 2026 21:37:56 GMT  
		Size: 16.5 MB (16460487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b651523293ab1df905e2c4534508bdf3067e9b9f74d67533aaf5561228c06005`  
		Last Modified: Fri, 18 Dec 2026 21:37:56 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9a62159fe5593320eb90365fca240d9867b6748aa3ece9e902e00450d55e04`  
		Last Modified: Fri, 18 Dec 2026 21:37:57 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba918100e30dd9d42fb9f2ce34bb9ce779c524493085ace314ac0cd6eeeb3d0`  
		Last Modified: Fri, 18 Dec 2026 21:37:57 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ce5cd49caa44fb9dd8d8f009fdd1352f147a35af527d193e6f7731e8bfb4a2`  
		Last Modified: Fri, 18 Dec 2026 21:37:57 GMT  
		Size: 5.1 KB (5136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:312735752e79299efaafe440a455e2caec19d8ca6c174d7c29b7b797397173ff`  
		Last Modified: Fri, 18 Dec 2026 21:37:58 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69dd825f112a734c53110ca57a924a544995eb89ec455cc76131aa399e2d6804`  
		Last Modified: Fri, 18 Dec 2026 21:37:58 GMT  
		Size: 73.5 KB (73450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4228d2df35f304dc2a015cf7431f0edecbd6fb2c9d0170a9a7bdaf4149d88c1`  
		Last Modified: Fri, 18 Dec 2026 21:37:59 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10d324d68fd9d6bdb8e50a62f205f3c67ef1d6960817d2cc9601d2e28464ec39`  
		Last Modified: Fri, 18 Dec 2026 21:37:59 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.6.0` - unknown; unknown

```console
$ docker pull kibana@sha256:a2a5cca3fa1a764363762824ad97890446d3203d341bdbdab7e1f4c7b62c9127
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6165331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b516d2f6f711ba51f9863ca3d31c822af17521d0275bd92e5b8d2b9ebea1237`

```dockerfile
```

-	Layers:
	-	`sha256:3e299f8d82161b953a7e90bcaa33b8bd831720f024eec14bff576e68563ab53b`  
		Last Modified: Fri, 18 Dec 2026 21:37:55 GMT  
		Size: 6.1 MB (6121848 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c618c6a8db2cdc2ff0a37f50923d467265bb8564a4e9941c12981718156908e1`  
		Last Modified: Fri, 18 Dec 2026 21:37:54 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
