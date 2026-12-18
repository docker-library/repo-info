<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `elasticsearch`

-	[`elasticsearch:8.19.26`](#elasticsearch81926)
-	[`elasticsearch:9.5.8`](#elasticsearch958)
-	[`elasticsearch:9.6.0`](#elasticsearch960)

## `elasticsearch:8.19.26`

```console
$ docker pull elasticsearch@sha256:7c241dfffb830f9603c8734dbc8d93e6e010e28bd75fececdf609736c7daeefe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:8.19.26` - linux; amd64

```console
$ docker pull elasticsearch@sha256:c6bb5c68ed997e8c98d42f427fc047535b2380ef5cf522f5b96a5043d8b71252
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **718.8 MB (718760518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:083d81160dc13fdf426ec012388fdd05c172968f7b32a25afea4510c7ead345a`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Wed, 16 Dec 2026 02:34:53 GMT
RUN ln -sf bash /bin/sh && for iter in 1 2 3 4 5 6 7 8 9 10; do       export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get upgrade -y &&       apt-get install -y --no-install-recommends         ca-certificates curl netcat-openbsd p11-kit unzip zip  &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* &&       exit_code=0 && break ||         exit_code=$? && echo "apt-get error: retry $iter in 10s" && sleep 10;     done;     exit $exit_code # buildkit
# Wed, 16 Dec 2026 02:34:53 GMT
RUN userdel -r ubuntu &&     groupadd -g 1000 elasticsearch &&     useradd --uid 1000 --gid 1000 --home-dir /usr/share/elasticsearch --create-home --shell /bin/bash elasticsearch &&     usermod -aG root elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 16 Dec 2026 02:34:53 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 16 Dec 2026 02:34:53 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 16 Dec 2026 02:35:39 GMT
COPY --chown=0:0 /usr/share/elasticsearch /usr/share/elasticsearch # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:35:40 GMT
ENV SHELL=/bin/bash
# Wed, 16 Dec 2026 02:35:40 GMT
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
RUN chmod g=u /etc/passwd &&     chmod 0555 /usr/local/bin/docker-entrypoint.sh &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
COPY bin/docker-openjdk /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
RUN /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 16 Dec 2026 02:35:40 GMT
LABEL org.label-schema.build-date=2026-11-19T05:07:06.704032607Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=c4a373185f14fffc55d2c04c3def6368addab03b org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T05:07:06.704032607Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=c4a373185f14fffc55d2c04c3def6368addab03b org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 16 Dec 2026 02:35:40 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:35:40 GMT
CMD ["eswrapper"]
# Wed, 16 Dec 2026 02:35:40 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5e59ca165ec844cc82e3cf7788ac9f4dd91cd5d3af18c05d8f126401f788179`  
		Last Modified: Wed, 16 Dec 2026 02:37:00 GMT  
		Size: 4.9 MB (4908004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25742ab42ca562e8b1cdf17a838b77b8d791aeb83f39bf1540e2b944f4942911`  
		Last Modified: Wed, 16 Dec 2026 02:36:58 GMT  
		Size: 3.5 KB (3520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1dde07b26f3eb95ba84de4fca9950286ecca04d21a8305a7993b6f3f7c84b33`  
		Last Modified: Wed, 16 Dec 2026 02:37:28 GMT  
		Size: 683.8 MB (683788076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8563cc6f42ea5477c9629dc22d62397de75bfd7767ef42914467ced2b02bd8b`  
		Last Modified: Wed, 16 Dec 2026 02:36:59 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1081c4c88236df295a483c54af304c2ef1d2d414513f9fecb1fabd0493ad194`  
		Last Modified: Wed, 16 Dec 2026 02:37:01 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fadbafcc3e94e53a398c74c603942803e1e1484e2f988e1b41d13b0368064e2`  
		Last Modified: Wed, 16 Dec 2026 02:37:01 GMT  
		Size: 164.2 KB (164177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae1137c91cbbf22bfca205787c87d9d177a817815e000b8be5dbbab4056bcc33`  
		Last Modified: Wed, 16 Dec 2026 02:37:02 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bf9ee88873d3f4d03f1af51066beff7eb6c5fd6a03249aad5b875e0e46977ac`  
		Last Modified: Wed, 16 Dec 2026 02:37:03 GMT  
		Size: 89.2 KB (89236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:8.19.26` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:4c393ef0e02b29da1d10d89c305949028c3a41cf5551c5122f410f8bdcf4bb2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.5 MB (3532388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b1d5144ab449a7b35cf91147f8889dfc4a528545f41a66f29b1f52d03d31b04`

```dockerfile
```

-	Layers:
	-	`sha256:081fe9555c8894e4197d35162ea93d3e3941cc03d1b90c6ade757b62917c4218`  
		Last Modified: Wed, 16 Dec 2026 02:36:59 GMT  
		Size: 3.5 MB (3495573 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4eab927ce7f4d14a5463165f8e22760074c5b98848d2d4e9b4fd25b820e51606`  
		Last Modified: Wed, 16 Dec 2026 02:36:58 GMT  
		Size: 36.8 KB (36815 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:8.19.26` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:7d23031c8390a1a80867b14eae57c8b02b0f3396e6586fd1f240c65afc5a598c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **566.8 MB (566812249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d89abc719fb6f09fdb101df1f63998c1c734af4bb5ebb619380451f6bcf05d08`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Wed, 16 Dec 2026 02:36:28 GMT
RUN ln -sf bash /bin/sh && for iter in 1 2 3 4 5 6 7 8 9 10; do       export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get upgrade -y &&       apt-get install -y --no-install-recommends         ca-certificates curl netcat-openbsd p11-kit unzip zip  &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* &&       exit_code=0 && break ||         exit_code=$? && echo "apt-get error: retry $iter in 10s" && sleep 10;     done;     exit $exit_code # buildkit
# Wed, 16 Dec 2026 02:36:28 GMT
RUN userdel -r ubuntu &&     groupadd -g 1000 elasticsearch &&     useradd --uid 1000 --gid 1000 --home-dir /usr/share/elasticsearch --create-home --shell /bin/bash elasticsearch &&     usermod -aG root elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 16 Dec 2026 02:36:28 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 16 Dec 2026 02:36:28 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 16 Dec 2026 02:36:59 GMT
COPY --chown=0:0 /usr/share/elasticsearch /usr/share/elasticsearch # buildkit
# Wed, 16 Dec 2026 02:36:59 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 16 Dec 2026 02:36:59 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:36:59 GMT
ENV SHELL=/bin/bash
# Wed, 16 Dec 2026 02:36:59 GMT
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:36:59 GMT
RUN chmod g=u /etc/passwd &&     chmod 0555 /usr/local/bin/docker-entrypoint.sh &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 16 Dec 2026 02:36:59 GMT
COPY bin/docker-openjdk /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 16 Dec 2026 02:36:59 GMT
RUN /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 16 Dec 2026 02:36:59 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 16 Dec 2026 02:36:59 GMT
LABEL org.label-schema.build-date=2026-11-19T05:07:06.704032607Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=c4a373185f14fffc55d2c04c3def6368addab03b org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T05:07:06.704032607Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=c4a373185f14fffc55d2c04c3def6368addab03b org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 16 Dec 2026 02:36:59 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:36:59 GMT
CMD ["eswrapper"]
# Wed, 16 Dec 2026 02:36:59 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d24357545583c77a29f41ad2103fe724d9bf7e377fc319d9eab47095c058841`  
		Last Modified: Wed, 16 Dec 2026 02:38:11 GMT  
		Size: 4.9 MB (4917613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d3b01d6b038d376de16a507ff2082ea611a963b1fddccc625e6ef25f8be0547`  
		Last Modified: Wed, 16 Dec 2026 02:38:10 GMT  
		Size: 3.5 KB (3526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28297720961a09f9f60d75af3a8ba3c03b924b0dc2fb84e0034807271740d23a`  
		Last Modified: Wed, 16 Dec 2026 02:38:21 GMT  
		Size: 532.7 MB (532662217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2a1bbb4e4d18cd0ec6ae902c9c762f2ef6cfcd7fc1d922b233a8daf8a89148a`  
		Last Modified: Wed, 16 Dec 2026 02:38:11 GMT  
		Size: 9.1 KB (9104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7ac864bf0c4c661ac6dbca5ef58d65877fb217f62c1eef4b0c94cfadf933f1f`  
		Last Modified: Wed, 16 Dec 2026 02:38:12 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e6e91547e8e1eb7e056e479b5c9c0cb53058ddd215f41c92e3b9869cf85fb57`  
		Last Modified: Wed, 16 Dec 2026 02:38:12 GMT  
		Size: 160.7 KB (160689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:997da42f1b3555740d6b975278c0d5f4c53c44b60964fc939590d3c66300018d`  
		Last Modified: Wed, 16 Dec 2026 02:38:12 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65448c850e3254f422aeed8d8811f420fd990b0444ad2ecc36e6a91d88f76d38`  
		Last Modified: Wed, 16 Dec 2026 02:38:13 GMT  
		Size: 89.2 KB (89234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:8.19.26` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:187b6068b21e8471028529f9dcc571426991aa0619f22b2ce95ac9cb17a94ec8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.5 MB (3533004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f990b15dd6e8d70464401e99990ba1f27045f3226adeca65052c6e07872f373e`

```dockerfile
```

-	Layers:
	-	`sha256:9889a09556745d6cb2d7e11042da00a62c2f4129f658aab6b0ff7aa3ee1bc376`  
		Last Modified: Wed, 16 Dec 2026 02:38:11 GMT  
		Size: 3.5 MB (3495986 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f0a31d11da3447aeddfe1f4a29a76cc408c49b90ab3c816d02b09dfb9f81935`  
		Last Modified: Wed, 16 Dec 2026 02:38:11 GMT  
		Size: 37.0 KB (37018 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.5.8`

```console
$ docker pull elasticsearch@sha256:99d92f415d850f5b96e395b444c765d8ac06d3c9b8e64c36fa7b15aae52fbd5a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.8` - linux; amd64

```console
$ docker pull elasticsearch@sha256:4c17a1d3930045b89a8318adcd87232609af8292af955776519fd659fb4814c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **758.5 MB (758540881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef2d1c8a8f83c7707d09efbf3d9338aae7e020278621f8a42927e65a68335e31`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Fri, 18 Dec 2026 21:29:07 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:29:07 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 18 Dec 2026 21:31:09 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:31:09 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:31:09 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 18 Dec 2026 21:31:19 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 18 Dec 2026 21:31:19 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 18 Dec 2026 21:31:19 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:31:19 GMT
ENV SHELL=/bin/bash
# Fri, 18 Dec 2026 21:31:19 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:31:19 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 18 Dec 2026 21:31:19 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 18 Dec 2026 21:31:19 GMT
LABEL org.label-schema.build-date=2026-12-09T22:05:03.325294881Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T22:05:03.325294881Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Fri, 18 Dec 2026 21:31:19 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 18 Dec 2026 21:31:19 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:31:19 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:31:19 GMT
CMD ["eswrapper"]
# Fri, 18 Dec 2026 21:31:19 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b09ce790f1fb33e44094d6e8a90daa62dde64f2c1883543cddcefe9053ad8d60`  
		Last Modified: Fri, 18 Dec 2026 21:32:47 GMT  
		Size: 4.4 MB (4387623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37407370beb8f2231a4d4db4f14696f29e6a185265062b98b1e51fe13201dd82`  
		Last Modified: Fri, 18 Dec 2026 21:32:46 GMT  
		Size: 1.5 KB (1526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82b9bc61d8d37901027e585ee629311a64482ce520e85b2f722192f729ff7814`  
		Last Modified: Fri, 18 Dec 2026 21:32:46 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46f56d25a70187d4b43b5faf857f1f8063c84f4347c19431b0a9be748484b124`  
		Last Modified: Fri, 18 Dec 2026 21:33:00 GMT  
		Size: 713.4 MB (713434029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:944778d8628de696be9e9393324ca6c694693753facbc2af47f39280b0af8141`  
		Last Modified: Fri, 18 Dec 2026 21:32:48 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83ead99a10d5ef439339d74815d779ba32b0481330d753558f11c5b58254fcf1`  
		Last Modified: Fri, 18 Dec 2026 21:32:48 GMT  
		Size: 1.7 KB (1722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0df4656f8a635104327bfebc27ac6e73fc4435a40af563ee891778dd07e7cd05`  
		Last Modified: Fri, 18 Dec 2026 21:32:48 GMT  
		Size: 75.2 KB (75169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6af5cdb7da06424fcdf57cab41d47bad93ee39edfc788e99175602972820555b`  
		Last Modified: Fri, 18 Dec 2026 21:32:49 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.8` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:a17ebe88d79150f99887a2c22a08cca1854be94bfdca075b10a809b9c1438da3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2991803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf6aa809ebaaa42a9653241880491b3be12ed4ca4c982437cbc72b62f20c0c1`

```dockerfile
```

-	Layers:
	-	`sha256:d4fc939ce5d95ca38d841c0b5bf11b3d97f14c14b38eb40d31945b53f705370f`  
		Last Modified: Fri, 18 Dec 2026 21:32:47 GMT  
		Size: 3.0 MB (2956895 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:36f65ad4fae42d562137e50c12f960421761fbd762429aa96ee93e67809fd2fc`  
		Last Modified: Fri, 18 Dec 2026 21:32:47 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.8` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:34a96b0cb9819766566e46c4f3c83943bc3bdb70276316c4b8d83b5361d4612f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **603.1 MB (603137469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd3c2dafdda4a152dd6ccabbdc61cd2dd72c559c8668d9c3bfca3f5913930cde`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Fri, 18 Dec 2026 21:28:12 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:28:12 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 18 Dec 2026 21:29:15 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:29:15 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:29:15 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 18 Dec 2026 21:29:22 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 18 Dec 2026 21:29:22 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 18 Dec 2026 21:29:22 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:29:22 GMT
ENV SHELL=/bin/bash
# Fri, 18 Dec 2026 21:29:22 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:29:22 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 18 Dec 2026 21:29:22 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 18 Dec 2026 21:29:22 GMT
LABEL org.label-schema.build-date=2026-12-09T22:05:03.325294881Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T22:05:03.325294881Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Fri, 18 Dec 2026 21:29:22 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 18 Dec 2026 21:29:22 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:29:22 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:29:22 GMT
CMD ["eswrapper"]
# Fri, 18 Dec 2026 21:29:22 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5cb2a22497b986b3efbc8bb9353bb221896cbc862edac3403f0f1a557e937d8`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 4.4 MB (4383278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a452e28316a2bea85fc0a16cc5cb9a71bdd1e18faf219fca371bfe57acc1c530`  
		Last Modified: Fri, 18 Dec 2026 21:30:39 GMT  
		Size: 1.5 KB (1532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83988e8f0b734039a7831a9a6e5e59b413f7644c97b493b79d76a004eb875fab`  
		Last Modified: Fri, 18 Dec 2026 21:30:39 GMT  
		Size: 9.1 KB (9103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e25d93f7a42dbe08943aa408a3326dde745e2b3833e1f1d2d1e0a31a0fc9006`  
		Last Modified: Fri, 18 Dec 2026 21:30:49 GMT  
		Size: 559.9 MB (559915897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63f7006b2a34643d9719a75e60ec117e3aa84deb3c4e77c4da1ba8c1983849b5`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c0234a08e9b246f5d1c7f20f0f162730e7c77fa74f2d5fa935975c83138484`  
		Last Modified: Fri, 18 Dec 2026 21:30:41 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8181a8081706ad0019b0639d61ef5b70ec398c9a3fb80d050bc9c506a524b55`  
		Last Modified: Fri, 18 Dec 2026 21:30:41 GMT  
		Size: 74.1 KB (74107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f1fd1a1a6dc32e0dc6961e214d0538d49db35aad21bc593f1a63e2b6a9495ca`  
		Last Modified: Fri, 18 Dec 2026 21:30:42 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.8` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:95329cb6f8c4705a0edec2a785c6ab95f6ca5b400da8710958a09ab12e7970ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2990765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f99dcf500f5923743a62ef08ff0611ad90288b447d2d5e147b5e9473653c385`

```dockerfile
```

-	Layers:
	-	`sha256:18ffbcff6cc47756b3ca839643b9e9b55dc486d5a5023f3d9dd589550da626bc`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 3.0 MB (2955675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:735c0e6862baad8e31f0437d1a1315a34928c7cf5fd22e0c2af5d12f331ed53f`  
		Last Modified: Fri, 18 Dec 2026 21:30:39 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.6.0`

```console
$ docker pull elasticsearch@sha256:48b1ab981c4d6b5589eece05dcb26269fd4957105adcfadfca07a2c54b3f5b68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.6.0` - linux; amd64

```console
$ docker pull elasticsearch@sha256:08204de32ab12016393439e7196d51ceaa059608b204c0333b710a3c532cd5a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **766.0 MB (766013703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d44095db2cc0d0cc56bb3403505bbba83ec13b123d51950ae59e9794bd791af`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Fri, 18 Dec 2026 21:29:12 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:29:12 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 18 Dec 2026 21:30:35 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:30:35 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:30:35 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 18 Dec 2026 21:30:45 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:30:45 GMT
ENV SHELL=/bin/bash
# Fri, 18 Dec 2026 21:30:45 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 18 Dec 2026 21:30:45 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:30:45 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 18 Dec 2026 21:30:45 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:30:45 GMT
CMD ["eswrapper"]
# Fri, 18 Dec 2026 21:30:45 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f51657466b46ae6d4e807927a2ec33c84298256d496b77d157863445599ec16a`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 4.4 MB (4387624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b645cc26b0617d9bf09430d8d79ca2748aba6cfa1dd5d1069ce33f883de6b99b`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4097acd553cdaa6edd3f11c7dffe13e0171520ce949f353fd0cd086414f7c2f2`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 9.5 KB (9533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cd1d0d451bf01533f7a083ce8ebd3efe920d766cf326cb9b73cffacbf860c6`  
		Last Modified: Fri, 18 Dec 2026 21:32:28 GMT  
		Size: 720.9 MB (720906840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb948f30c7ae2961c8891d02a22c35d97b10e29ee06d3d124e4ac29b02e00e5c`  
		Last Modified: Fri, 18 Dec 2026 21:32:16 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d6bac8da92fece7e859c008e9330697dd2688589090c3928148347309916052`  
		Last Modified: Fri, 18 Dec 2026 21:32:16 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2cee3e1783b90e3dcd32be6c0066d0d72550c29ce61cdb3d0c92051ebbdcd43`  
		Last Modified: Fri, 18 Dec 2026 21:32:17 GMT  
		Size: 75.2 KB (75172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdbe7a288a123dfa6f999d08c54eed429b7412125f1af46fb918ae69cade52d3`  
		Last Modified: Fri, 18 Dec 2026 21:32:18 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:35e9593bf1aff6c39c1ae57465b137f3f9d348338026d44eadf782df71d2d22c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2820921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6a774b37a5f6abff90df4c58cb2a23ff5eff86189491d948e82d3927330c0e4`

```dockerfile
```

-	Layers:
	-	`sha256:ecc97744352cfdd62640f111c401c932283ce9c1145144647b8aa8f09d7b0153`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 2.8 MB (2786013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f658ca0c512b47561b6c4e2213ba1792eb6d31b793f61ff431cccde778c207a1`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.6.0` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:8fb99f13ef38cc3410278b5d132df859ade96f84481fab83a4ff40bbc23b0cfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **609.6 MB (609558615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67f89ff9f81ef40cc2a90190204146ffe03717d60da715d3bf338cf43adb5ace`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Fri, 18 Dec 2026 21:28:11 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:28:11 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:29:30 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:29:37 GMT
ENV SHELL=/bin/bash
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:29:38 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 18 Dec 2026 21:29:38 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 18 Dec 2026 21:29:38 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:29:38 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 18 Dec 2026 21:29:38 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:29:38 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:29:38 GMT
CMD ["eswrapper"]
# Fri, 18 Dec 2026 21:29:38 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab9dd305452f50ea6236f210fe3587ac8d163b1382258ce818e4c43b2551c3bc`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 4.4 MB (4383270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fbfd0d8d2d6dfffb0cce9980d46ad0b80e381ce3450740c01756d5bb0be6d8b`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc4a0e7161a149ea35452178c32cb5972b8aae0edb24b0b10196c23898be4c35`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 9.1 KB (9103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9060f2befcc331d49edf529e3bbf3117b4f4d2a4309f4ecab95243aaa13c82c`  
		Last Modified: Fri, 18 Dec 2026 21:31:07 GMT  
		Size: 566.3 MB (566337054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1587e0e65f4877d50010d91e610bc65e8eebeb406f81427727fd3e82cc897b0`  
		Last Modified: Fri, 18 Dec 2026 21:30:58 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2b4b44c60151b98b9e67d37456bc89e843403bb84b8adf234748e4783a7ecae`  
		Last Modified: Fri, 18 Dec 2026 21:30:58 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591aedfa275db2e9b5e2b7874f35eeef957ffeff6316dbae8f3eb12cfc4db4e5`  
		Last Modified: Fri, 18 Dec 2026 21:30:59 GMT  
		Size: 74.1 KB (74106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:640c4275f237a9128785b274f7b4d404e21c4f530e48f1ba87f4b0417c4b76d1`  
		Last Modified: Fri, 18 Dec 2026 21:30:59 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:97d5efe67502b0ea105979680437db2839343aefe123efbdd05655b4f2caa33d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2819883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37507d211d3daba725cd5b3533366a2b897fe744dc26285a24505a2adc0d83fe`

```dockerfile
```

-	Layers:
	-	`sha256:0732c131b9b86cf1c4e14be33321ae4deca5aa8187be21ea009b170a723cdd43`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 2.8 MB (2784793 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95970bb0d6ef4e9851ba9148c0faf9b7e40c34f9022db407928e00600cdc2458`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json
