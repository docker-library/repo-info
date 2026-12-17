<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `elasticsearch`

-	[`elasticsearch:8.19.26`](#elasticsearch81926)
-	[`elasticsearch:9.4.10`](#elasticsearch9410)
-	[`elasticsearch:9.5.8`](#elasticsearch958)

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

## `elasticsearch:9.4.10`

```console
$ docker pull elasticsearch@sha256:4944773fba92dbd0d0811caa730090c6b4764bd7b088254ed5143404ecc7f981
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.4.10` - linux; amd64

```console
$ docker pull elasticsearch@sha256:27ac9bceb6bd239005047e584bd8b1c4a47079b4dd3eab9202d94b575335afe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **864.4 MB (864403377 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b6a7d51edc802c06d91de1cafe6a4eb436b7585f998d778b1b22039c95c1084`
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
# Fri, 11 Dec 2026 00:30:35 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:35 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 11 Dec 2026 00:31:14 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:31:14 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:31:14 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 11 Dec 2026 00:31:25 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:31:25 GMT
ENV SHELL=/bin/bash
# Fri, 11 Dec 2026 00:31:25 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 11 Dec 2026 00:31:25 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Fri, 11 Dec 2026 00:31:25 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 11 Dec 2026 00:31:25 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:31:25 GMT
CMD ["eswrapper"]
# Fri, 11 Dec 2026 00:31:25 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea841f1a3b98064660f6ae579a23adbe1a460c071916e5aaffe141b3d11f8e4`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 4.4 MB (4386683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60fb31992b632d40c507efe323ca8b1965d01ca775a4caacf77353c8dcacd42`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dad0498ccbc57ab72c55df8616457b7f0fa746675b5ebba55102558a9b685426`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10411983c86fc2af64980eba22f23f2d7b3614f27a25c672d01b09699287303f`  
		Last Modified: Fri, 11 Dec 2026 00:32:38 GMT  
		Size: 819.3 MB (819293322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e80c48a03a6bf6980982d07e468c5390eed934803714fd58e2bc62aab28592a`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecefa17bf287cc953c2bb28f9883450326ddd7c554afdec31d686f5af88eb212`  
		Last Modified: Fri, 11 Dec 2026 00:32:22 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1cae67d2de059b654023cd52041f593eff474537f2c50347436bc703742ea69`  
		Last Modified: Fri, 11 Dec 2026 00:32:22 GMT  
		Size: 75.2 KB (75165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c61942fea8e1741547ff240ff41fe051f9faaba2b98e0448470e8aa75c58d0`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:41414fd12c4efa6870e80f665b6377948dfd329a1762bd88dc8a6bd879efa356
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2402616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f41b5ffb17b09eece7aa19ff68010ed0f68785b3ab8829b9c4caa2a387193bf`

```dockerfile
```

-	Layers:
	-	`sha256:ab7c129bdb5b2c892e13930932b1fe025ff7cdbed045010f271290db41892bfc`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 2.4 MB (2368439 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06b6aaf86bd70e3d7e0eb096504f67d98681faf13fc12d23f2f1f588494f1f04`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 34.2 KB (34177 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.4.10` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:b6195dca057b71d9b8db987add794e5eab47a83122662233a3d0463dd2aec596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **709.0 MB (709024600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d712a45aaeb7ec5f784060aa9b6cba124471f657cd5275767aea7654dc0eda7`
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
# Fri, 11 Dec 2026 00:29:44 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:44 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 11 Dec 2026 00:30:47 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:30:47 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:30:48 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 11 Dec 2026 00:30:55 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:30:55 GMT
ENV SHELL=/bin/bash
# Fri, 11 Dec 2026 00:30:55 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 11 Dec 2026 00:30:55 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Fri, 11 Dec 2026 00:30:55 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 11 Dec 2026 00:30:55 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:55 GMT
CMD ["eswrapper"]
# Fri, 11 Dec 2026 00:30:55 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c287f475f3b41c1e0a694fe36aea94bdd812be2e39f3614b1ccd1a75616c6fc9`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 4.4 MB (4379472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa32022f13e0e226ac24d5672da69b83cd6aeb4f010734347efe8fe199d3726b`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e94a345bcf676a21e11fe0a246aaad35610391b95b4ac628e9d0db9cae405f`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8a2911bc7b3630d1939e2d61d1e0c3f2e26d6aa9ab38f2e69682dc9909c067`  
		Last Modified: Fri, 11 Dec 2026 00:31:56 GMT  
		Size: 665.8 MB (665848999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:878258956aa9ecd2456fe8e4dcc20692fc5bb8df7daded0e499042cc554b3e8b`  
		Last Modified: Fri, 11 Dec 2026 00:31:42 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23d025d56325f20bca450ad5170f6e8898a38a1e0ffc8f68a6abf51ae6db0278`  
		Last Modified: Fri, 11 Dec 2026 00:31:42 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a28ae6b2acc58e4ededce652d6c2afc292bd4b29387efd2f81c7fe3cb4f6c6e9`  
		Last Modified: Fri, 11 Dec 2026 00:31:43 GMT  
		Size: 74.1 KB (74104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af3497df03af1c356b657b15fb288718c15ac788521ef368b0cebacf223f067d`  
		Last Modified: Fri, 11 Dec 2026 00:31:43 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:236aec075dbfddccc3c309baf9f9039066cd771df5e8ded8738d9def4842fa48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2791472176d1f9680e11ec1a104499122aaca779c05e3d35954794b647025360`

```dockerfile
```

-	Layers:
	-	`sha256:81fa25a452d972303b0c2a1cfbf85b37522618d91eb89de25bf190d6c8ac2d7f`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 2.4 MB (2367219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d777c45efd2c9e5f958e8d407c69578b3b50998afc0a9282a163f3324abf3885`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 34.4 KB (34359 bytes)  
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
