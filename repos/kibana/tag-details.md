<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.26`](#kibana81926)
-	[`kibana:9.4.10`](#kibana9410)
-	[`kibana:9.5.8`](#kibana958)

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

## `kibana:9.5.8`

```console
$ docker pull kibana@sha256:1ece52d218a6ac25301414b9b85afffc2b6c41c1333fa914731bc1c289ea71eb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.8` - linux; amd64

```console
$ docker pull kibana@sha256:80f1571f197e7b62a31723536ee0497a713f7b8b8c00ba61a0af9dfe8d7391b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **540.5 MB (540494766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:611ec9bb01f37ed088d8cde7e808e7e1ae1cf4f571932eb0ae4769d025d67863`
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
# Thu, 17 Dec 2026 00:49:37 GMT
EXPOSE map[5601/tcp:{}]
# Thu, 17 Dec 2026 00:49:37 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Thu, 17 Dec 2026 00:57:16 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Thu, 17 Dec 2026 00:57:16 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Thu, 17 Dec 2026 00:57:17 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Thu, 17 Dec 2026 00:57:17 GMT
RUN fc-cache -v # buildkit
# Thu, 17 Dec 2026 00:57:17 GMT
WORKDIR /usr/share/kibana
# Thu, 17 Dec 2026 00:57:17 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Thu, 17 Dec 2026 00:57:17 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 00:57:17 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 00:57:17 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Thu, 17 Dec 2026 00:57:17 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 00:57:18 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Thu, 17 Dec 2026 00:57:18 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Thu, 17 Dec 2026 00:57:18 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Thu, 17 Dec 2026 00:57:18 GMT
LABEL org.label-schema.build-date=2026-12-09T21:19:42.146Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=fd62fb58f806a63e30797710d4332b14763ee52f org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T21:19:42.146Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=fd62fb58f806a63e30797710d4332b14763ee52f org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Thu, 17 Dec 2026 00:57:18 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Thu, 17 Dec 2026 00:57:19 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 17 Dec 2026 00:57:19 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Thu, 17 Dec 2026 00:57:19 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Thu, 17 Dec 2026 00:57:19 GMT
USER 1000
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8edee72f69e6e45e1e86e91b6d33b5ff3fe0ddbf2c4d8fdf07b640c08fa8e031`  
		Last Modified: Thu, 17 Dec 2026 00:58:53 GMT  
		Size: 19.3 MB (19328987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e33ef45795f3804ed5902c5349b477df65a1377189515f0ccad673e6443e754`  
		Last Modified: Thu, 17 Dec 2026 00:59:05 GMT  
		Size: 464.0 MB (463973866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81e9bc1a46e1ba3a9e62536de7cc754b219ff5cebd76169c42d23f4a594c1a0c`  
		Last Modified: Thu, 17 Dec 2026 00:58:51 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:960e53b86fdc7736b8fef964407946d15b3b30432870889340c0d7fdc912d56e`  
		Last Modified: Thu, 17 Dec 2026 00:58:52 GMT  
		Size: 16.5 MB (16460481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf6c69a12ff4d8823ec35807845e900e713e8a3fa471eb3bb3e09c2fe4cf736`  
		Last Modified: Thu, 17 Dec 2026 00:58:53 GMT  
		Size: 5.2 KB (5220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cf5e91fdf2b960f04cefd84b01f325f147271a34d79d55a04b2bdce5be9b016`  
		Last Modified: Thu, 17 Dec 2026 00:58:54 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6824f5c53cf86a28c6831b0b4822451ae5da8c8d238b6d2c640510bc2f7205be`  
		Last Modified: Thu, 17 Dec 2026 00:58:54 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e848408febbb1b38664660b384a823eb9233189c656104d243b6246d4bfd794c`  
		Last Modified: Thu, 17 Dec 2026 00:58:54 GMT  
		Size: 5.0 KB (5013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbfbddcd249d1b80bc13d6feb6b19f09b2b99b25ef2148bbcaa2cabc2105208`  
		Last Modified: Thu, 17 Dec 2026 00:58:55 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0df74f96617929da264971329ff2d980a31edc71d2c75ed9b0f28b4acbbf940d`  
		Last Modified: Thu, 17 Dec 2026 00:58:55 GMT  
		Size: 74.5 KB (74525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c17be9faf0c8e52292ec2cfbe2eb7015bb59ab68c70d8d77f46fb34616c016`  
		Last Modified: Thu, 17 Dec 2026 00:58:55 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6771f657708d534f4632bc042f41e9450c1bd09d892a9c24fdd4d3f0e8c71dbb`  
		Last Modified: Thu, 17 Dec 2026 00:58:56 GMT  
		Size: 1.7 KB (1709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.8` - unknown; unknown

```console
$ docker pull kibana@sha256:554167b04cb3aa052f0c000b3fa46d9e699aa8a73864464ca2b55330494937d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6154050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d00e77c95264bb545119ebea1c6dbdb4c9f6b3eba0a6f6a9683314398ce1997b`

```dockerfile
```

-	Layers:
	-	`sha256:ad8dfc030bec27849b3eea0e046323241e1989455437391dc1e1df00f43f607a`  
		Last Modified: Thu, 17 Dec 2026 00:58:52 GMT  
		Size: 6.1 MB (6110824 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4b7d229453ea92489741aad712819678e8b8a09edd8ed9c931a0f83fe8cdd51`  
		Last Modified: Thu, 17 Dec 2026 00:58:51 GMT  
		Size: 43.2 KB (43226 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.8` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:9e3ec2fde27edfb52e97f1e11866eb14b36721c21a9f0d3f85301855993c77f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **551.3 MB (551339011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c95cee56a66aeb64900733dcd17e353d972ec35e6ce38b0c57809fe7caee0822`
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
# Thu, 17 Dec 2026 00:35:34 GMT
EXPOSE map[5601/tcp:{}]
# Thu, 17 Dec 2026 00:35:34 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Thu, 17 Dec 2026 00:41:38 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Thu, 17 Dec 2026 00:41:38 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Thu, 17 Dec 2026 00:41:38 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Thu, 17 Dec 2026 00:41:38 GMT
RUN fc-cache -v # buildkit
# Thu, 17 Dec 2026 00:41:38 GMT
WORKDIR /usr/share/kibana
# Thu, 17 Dec 2026 00:41:38 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Thu, 17 Dec 2026 00:41:38 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 00:41:38 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 00:41:39 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Thu, 17 Dec 2026 00:41:39 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 00:41:39 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Thu, 17 Dec 2026 00:41:40 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Thu, 17 Dec 2026 00:41:40 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Thu, 17 Dec 2026 00:41:40 GMT
LABEL org.label-schema.build-date=2026-12-09T21:19:42.146Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=fd62fb58f806a63e30797710d4332b14763ee52f org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T21:19:42.146Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=fd62fb58f806a63e30797710d4332b14763ee52f org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Thu, 17 Dec 2026 00:41:40 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Thu, 17 Dec 2026 00:41:41 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 17 Dec 2026 00:41:41 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Thu, 17 Dec 2026 00:41:41 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Thu, 17 Dec 2026 00:41:41 GMT
USER 1000
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c34960ee122ae40a82ed12a1515da8080108b635c23bee93213c1eac8a9506a5`  
		Last Modified: Thu, 17 Dec 2026 00:43:33 GMT  
		Size: 19.3 MB (19266680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc1ef7e7528cc080f829a401852747e5fa621892b2a40cae10f1e65cd93afad0`  
		Last Modified: Thu, 17 Dec 2026 00:43:42 GMT  
		Size: 476.8 MB (476807664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c759cc9eec0d919847cb37512b2c39dbbc9aad6626897abf47a0596d242a9d94`  
		Last Modified: Thu, 17 Dec 2026 00:43:32 GMT  
		Size: 9.1 KB (9104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcc24550fa36df3d184e20ad48a0cb6a0232eda70bc90dd27ea12b76da614225`  
		Last Modified: Thu, 17 Dec 2026 00:43:33 GMT  
		Size: 16.5 MB (16460488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c96b2a229e8f81d5415fd507ebab64f5d965c2f54d3b1d26796d99c6b5a98866`  
		Last Modified: Thu, 17 Dec 2026 00:43:33 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01ce074ea1e54cfd3debffaa3677a044c05d9d8edd813764ef11adb61c711e8b`  
		Last Modified: Thu, 17 Dec 2026 00:43:35 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eeac9e71753e513637bb1a46ee4039dd9a41580f0b8ab1056515676c2b888d84`  
		Last Modified: Thu, 17 Dec 2026 00:43:35 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed78769ccca1e3a452cfada5969b789c383c26dded846b133cf2158c11b569d2`  
		Last Modified: Thu, 17 Dec 2026 00:43:35 GMT  
		Size: 5.0 KB (5012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59c1dd74176c8d0b74b8218598b1d5eb214bc2469fb1b96261a3ef2c754b45a`  
		Last Modified: Thu, 17 Dec 2026 00:43:36 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2c0991222b4990b0fbd96bbea2845356c398338d95165daabf50c82740458a5`  
		Last Modified: Thu, 17 Dec 2026 00:43:36 GMT  
		Size: 73.5 KB (73450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c165401e3d2bdff8003994e947a9676d71ec64a2a32b36256040574b16eec9ba`  
		Last Modified: Thu, 17 Dec 2026 00:43:36 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2294df5b86532e19c49392f01461a6a8615fc1b198d8d0b0fd9573fc574b2e4f`  
		Last Modified: Thu, 17 Dec 2026 00:43:37 GMT  
		Size: 1.7 KB (1709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.8` - unknown; unknown

```console
$ docker pull kibana@sha256:013a5bb8064a00108913d9745d79844ddabeb4c2842b9ab92208aae09a8c2b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6150285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1cd96a732b71c8ae60300be2d014fa7d6dbe2cedf9b4e923c84585e068eb5be4`

```dockerfile
```

-	Layers:
	-	`sha256:9969d9e234ddf84db5029d961ed26f670c85829beeb58eafbf40c9215962daf0`  
		Last Modified: Thu, 17 Dec 2026 00:43:33 GMT  
		Size: 6.1 MB (6106802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8365a2e88012360f81e53f7e09a23be14954846c75595aac7acf2f877c238ae`  
		Last Modified: Thu, 17 Dec 2026 00:43:32 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
