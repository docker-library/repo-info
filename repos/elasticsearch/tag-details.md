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
$ docker pull elasticsearch@sha256:5ec9e17ba2aefd2e7b7f3c68767523ec5d04d5b9d373c2cfa962e51a7ec717e4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.8` - linux; amd64

```console
$ docker pull elasticsearch@sha256:458bfa37745ce93a9c23eea69ee862d9f71a8b99bca49ad35189025c85ca0e61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **758.5 MB (758544048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee0e3df49c4295649f423c1f45fb2ae066d7b2a3c9fc8e06440b8624c758a1bc`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Thu, 17 Dec 2026 00:47:06 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 17 Dec 2026 00:47:07 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 17 Dec 2026 00:48:24 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 00:48:24 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 17 Dec 2026 00:48:24 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 17 Dec 2026 00:48:34 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 17 Dec 2026 00:48:35 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 17 Dec 2026 00:48:35 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 00:48:35 GMT
ENV SHELL=/bin/bash
# Thu, 17 Dec 2026 00:48:35 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:48:35 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 17 Dec 2026 00:48:35 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 17 Dec 2026 00:48:35 GMT
LABEL org.label-schema.build-date=2026-12-09T22:05:03.325294881Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T22:05:03.325294881Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Thu, 17 Dec 2026 00:48:35 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 17 Dec 2026 00:48:35 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 17 Dec 2026 00:48:35 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 00:48:35 GMT
CMD ["eswrapper"]
# Thu, 17 Dec 2026 00:48:35 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0360de699258bcee1d99f8c9623e9e0b65d0f7710721d240ed0ba03409d1deb`  
		Last Modified: Thu, 17 Dec 2026 00:50:01 GMT  
		Size: 4.4 MB (4386680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f49bf2134deb0eb85ef78ff881f104a1872a190b64f5781ecb4ae3b5ad5a727`  
		Last Modified: Thu, 17 Dec 2026 00:50:01 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b43df0190c413a86c8dd5cb1734e9bd941f44d619a29217d35f4906efd0e033`  
		Last Modified: Thu, 17 Dec 2026 00:50:01 GMT  
		Size: 9.5 KB (9533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa7d28c3501944351de8e432ed0259eab3760af5d7ed0054473e141a605720dd`  
		Last Modified: Thu, 17 Dec 2026 00:50:14 GMT  
		Size: 713.4 MB (713433989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4a856086ea3b91b2eb62f9d02a5fd51cdf4026849d97038c3d7478d902c00ba`  
		Last Modified: Thu, 17 Dec 2026 00:50:03 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c290e626d7836fabfed27454da34c5e0c03e87047db2d0003e215f89f52f8423`  
		Last Modified: Thu, 17 Dec 2026 00:50:03 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df05d7a93bd1b310a045fa48055c87397e2bd685abdc588a12b995909538aa27`  
		Last Modified: Thu, 17 Dec 2026 00:50:03 GMT  
		Size: 75.2 KB (75170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:987924b65183612bedd5d9e857cb2d39d9bfd702668a0792d82625f9147b0dfc`  
		Last Modified: Thu, 17 Dec 2026 00:50:04 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.8` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:197e1abc605ebc3ade9838e469c0f8853dc76f2c011fbe92056d123e6764c811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f7ccab568d13717f51efc315dbfbe2dbfb2bfd9fe6dd84a84be5417c47cd23`

```dockerfile
```

-	Layers:
	-	`sha256:9568b5ae3cd1330dbd7f3f6447527f7164849866b2c48a97dbd38a632fcc6001`  
		Last Modified: Thu, 17 Dec 2026 00:50:01 GMT  
		Size: 2.9 MB (2919720 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:766b33804b7b0f737e5e0026d54b035f892d96b9e5ab3d09a034fb4c9c4df817`  
		Last Modified: Thu, 17 Dec 2026 00:50:01 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.8` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:73427396390f6953534f2189e7f4ae0733e4676b7875e2993103c766b8031bc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **603.1 MB (603091596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c04e90bbc324c145a5e02335e090d9c3482aef46f08749cfb9817e68ee7d958a`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Thu, 17 Dec 2026 00:35:30 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 17 Dec 2026 00:35:30 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 17 Dec 2026 00:36:03 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 00:36:03 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 17 Dec 2026 00:36:03 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 17 Dec 2026 00:36:09 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 17 Dec 2026 00:36:09 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 17 Dec 2026 00:36:09 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 00:36:09 GMT
ENV SHELL=/bin/bash
# Thu, 17 Dec 2026 00:36:09 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:36:09 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 17 Dec 2026 00:36:09 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 17 Dec 2026 00:36:09 GMT
LABEL org.label-schema.build-date=2026-12-09T22:05:03.325294881Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.8 org.opencontainers.image.created=2026-12-09T22:05:03.325294881Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=2097d40679e90ca9c27e06bbe7f2c831fc68c213 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.8
# Thu, 17 Dec 2026 00:36:09 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.8 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 17 Dec 2026 00:36:09 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 17 Dec 2026 00:36:09 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 00:36:09 GMT
CMD ["eswrapper"]
# Thu, 17 Dec 2026 00:36:09 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f3040e532aa7c38d0561ee7674bf4809dbf5748300cbe3d792bdc20a6b6249b`  
		Last Modified: Thu, 17 Dec 2026 00:37:30 GMT  
		Size: 4.4 MB (4379502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73f35555e16bf7c8a05cbc13ac1911442c396f57f9a52e9d4828521698069052`  
		Last Modified: Thu, 17 Dec 2026 00:37:30 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73f3d1a24e152e82c19cb12155c8400a16a9e0c2ac8381ead83939782b7fc771`  
		Last Modified: Thu, 17 Dec 2026 00:37:29 GMT  
		Size: 9.1 KB (9103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dac649a0ca62ac836f65df5ffca4e2e0c02618f8a1e3ca4560103eb32a2236c0`  
		Last Modified: Thu, 17 Dec 2026 00:37:39 GMT  
		Size: 559.9 MB (559915964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fe30aeda4c67c82d84b40684f82592e432471653466ca137e547e196c0d835b`  
		Last Modified: Thu, 17 Dec 2026 00:37:31 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba1ee7655d677c01b137706211e79fa56ed46919ac911496aa5cc3ba6a444228`  
		Last Modified: Thu, 17 Dec 2026 00:37:31 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5834d0653b9f531a9f09799416d8fa883d68811169cb3f0235eb08c7114f0c6`  
		Last Modified: Thu, 17 Dec 2026 00:37:31 GMT  
		Size: 74.1 KB (74105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4d0fb47c989d68d9a397baa993a9d9ac8606aaa930d980831d03982f6d32472`  
		Last Modified: Thu, 17 Dec 2026 00:37:32 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.8` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:44890d20042497f7104c376158f3db15c883f42d1bd93c76e05338605ec4b91c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2953590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc08af3370c9633c89cf50c29487fab50c039a89fbeec01e44d4c7b6088a418a`

```dockerfile
```

-	Layers:
	-	`sha256:1646129dbc010783f1efcb0f17d2c827a2777a8846917038b3558c10e4ec01a5`  
		Last Modified: Thu, 17 Dec 2026 00:37:30 GMT  
		Size: 2.9 MB (2918500 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34dbef25ea6e29bac95ed7fac867a8412604ed425349b3e1573ebc27710cec4a`  
		Last Modified: Thu, 17 Dec 2026 00:37:30 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.6.0`

```console
$ docker pull elasticsearch@sha256:97bdf1be3e55c856549d281e53970879570476e111c6bc2dd07558d47c060c46
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.6.0` - linux; amd64

```console
$ docker pull elasticsearch@sha256:4eede0fa505c35302ce31bcf4d5ddace347559fafd164249b67700530ec450f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **766.0 MB (766017025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e15ee85ccfdfdde765809860823ee961560add6a4a31abf3f7c7210fa2ada4f9`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Thu, 17 Dec 2026 19:54:47 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 17 Dec 2026 19:54:47 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 17 Dec 2026 19:56:07 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 19:56:07 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 17 Dec 2026 19:56:07 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 17 Dec 2026 19:56:18 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 17 Dec 2026 19:56:18 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 17 Dec 2026 19:56:18 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 19:56:18 GMT
ENV SHELL=/bin/bash
# Thu, 17 Dec 2026 19:56:18 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:56:18 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 17 Dec 2026 19:56:18 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 17 Dec 2026 19:56:18 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Thu, 17 Dec 2026 19:56:18 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 17 Dec 2026 19:56:18 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 17 Dec 2026 19:56:18 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 19:56:18 GMT
CMD ["eswrapper"]
# Thu, 17 Dec 2026 19:56:18 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68137bf63a99ad9e7e809a7150eacfa4d6ba86cdf7e4f8f30041e5a10633c403`  
		Last Modified: Thu, 17 Dec 2026 19:57:49 GMT  
		Size: 4.4 MB (4386653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c0beb78bceb459d0480bee8b90526df89d34e404c93e65121232ac9a01dcfc8`  
		Last Modified: Thu, 17 Dec 2026 19:57:48 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c589a8ee63adf1a2deccf3b50176583c7e814ac81d4c992f98492f565803cd5`  
		Last Modified: Thu, 17 Dec 2026 19:57:48 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c58cb294801d17e2e5f1e90cabedd4361765833155113f76cd0b55481ff277d8`  
		Last Modified: Thu, 17 Dec 2026 19:58:14 GMT  
		Size: 720.9 MB (720906999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8eb0294aeb0ab937f03c8f71207b6f0f5b49973ee03e954c8b3c07a795905816`  
		Last Modified: Thu, 17 Dec 2026 19:57:50 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb6225745ff9b6cc6fce4549e8952ed8166734c8396ecbd3643b319901aa0841`  
		Last Modified: Thu, 17 Dec 2026 19:57:50 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7213eaf330df83f5534acfcb1b31711af826225b34c14b5e8cd26e93c6907dc8`  
		Last Modified: Thu, 17 Dec 2026 19:57:50 GMT  
		Size: 75.2 KB (75167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e48fec1b8e5080e7aa616fa59664f5d45426b956fcca44e8976f12521560210`  
		Last Modified: Thu, 17 Dec 2026 19:57:51 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:1c4c5423dbe9d8a6911914ec7c25589cc0ccd4a694328a53ac4faf06a0c70265
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2820921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ffee530a7de7cef2dbac8800e722d9b5b7e2891c4b1f236e0e8fdf8b586db34`

```dockerfile
```

-	Layers:
	-	`sha256:74a5f48ed4973ed1c3e393916590dfbd2365a8f5650f61dfc648beee38e67218`  
		Last Modified: Thu, 17 Dec 2026 19:57:49 GMT  
		Size: 2.8 MB (2786013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6d7d9792b50babf949af28946716d69408d44881aa8bb0152d7fd4f2b589877`  
		Last Modified: Thu, 17 Dec 2026 19:57:48 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.6.0` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:ba4c63ccb261bd3beb99e657049d73e7d8e8c4bfbed9269c0155e3ed122ebe03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **609.5 MB (609512704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31bcb7b0ec30125d78c90b85e4f565f245d7fd2ce1a2ead8d9cbebf56fa74f1f`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Thu, 17 Dec 2026 19:55:20 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 17 Dec 2026 19:55:20 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 17 Dec 2026 19:55:52 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 17 Dec 2026 19:55:52 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 17 Dec 2026 19:55:52 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 17 Dec 2026 19:55:58 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 17 Dec 2026 19:55:59 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 17 Dec 2026 19:55:59 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 19:55:59 GMT
ENV SHELL=/bin/bash
# Thu, 17 Dec 2026 19:55:59 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:55:59 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 17 Dec 2026 19:55:59 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 17 Dec 2026 19:55:59 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Thu, 17 Dec 2026 19:55:59 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 17 Dec 2026 19:55:59 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 17 Dec 2026 19:55:59 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 19:55:59 GMT
CMD ["eswrapper"]
# Thu, 17 Dec 2026 19:55:59 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47cc89fa96c843fe18f074b561f31b6d817c9111ba32aa7e6c425c57448e2c21`  
		Last Modified: Thu, 17 Dec 2026 19:57:21 GMT  
		Size: 4.4 MB (4379495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb1483b75cfa2be8a83d8ad2b08227d3277eab633b924f5b9fcd15261d6c1011`  
		Last Modified: Thu, 17 Dec 2026 19:57:20 GMT  
		Size: 1.5 KB (1526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0686c41bbbb45831b0eb6586c941e8d3ce0d2e7fd1058dd46cb2075764efc68b`  
		Last Modified: Thu, 17 Dec 2026 19:57:20 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:492e519662f7c544028fd20a945ac551dbe482b8d9d23608aa453aa8fc9372bc`  
		Last Modified: Thu, 17 Dec 2026 19:57:30 GMT  
		Size: 566.3 MB (566337085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63f2838226a2796a10a9ac6a46657f40b709ecbd5932008b61d0d54217e3c2a3`  
		Last Modified: Thu, 17 Dec 2026 19:57:22 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e779b746d170091c67e71223d9ba9d4d62c5e202a690b37a914b53654012e4b`  
		Last Modified: Thu, 17 Dec 2026 19:57:22 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e0253c8db046e47330a761a23c88303dbe4463ca04394acaaabadff2e5d507a`  
		Last Modified: Thu, 17 Dec 2026 19:57:22 GMT  
		Size: 74.1 KB (74104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e61e8717c2f4fa1484c8b5fc7238d6db0d5ddd01f3eaae418772cf7963d8f9f6`  
		Last Modified: Thu, 17 Dec 2026 19:57:23 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:33e336feedc3bc8e6f5fab06da57834a914c830061152f1e62df90fcff283b49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2819883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c28dba130f59173362a6c8321ddbd0fb1a9422e39f5d1426930cfa5cbd85c32c`

```dockerfile
```

-	Layers:
	-	`sha256:6837662dafc8cb9e7e6aae01c4dd19ab99ee09ed7c855ca46ab9664e337db4d9`  
		Last Modified: Thu, 17 Dec 2026 19:57:21 GMT  
		Size: 2.8 MB (2784793 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6cf4d43cf78637f35d7b598ef2796debfe5cf70691aa63746d5a03136b369fb5`  
		Last Modified: Thu, 17 Dec 2026 19:57:20 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json
