<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.27`](#kibana81927)
-	[`kibana:9.5.9`](#kibana959)
-	[`kibana:9.6.0`](#kibana960)

## `kibana:8.19.27`

```console
$ docker pull kibana@sha256:411ec7469ccb10453adddeafd36696de574a2b071580d7c22bbd665a58c88622
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:8.19.27` - linux; amd64

```console
$ docker pull kibana@sha256:900b9a89c035f1d00eafae959a6b936dd70bf6cf8fe79f452e0a1b27cdc244d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **463.2 MB (463168304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9e45314665ccfd2ca398f59e66e85767b4522458000c3e57016320087ddd595`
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
# Sat, 26 Dec 2026 23:07:09 GMT
EXPOSE map[5601/tcp:{}]
# Sat, 26 Dec 2026 23:07:09 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
RUN fc-cache -v # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
WORKDIR /usr/share/kibana
# Sat, 26 Dec 2026 23:15:19 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:15:19 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:15:20 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Sat, 26 Dec 2026 23:15:21 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Sat, 26 Dec 2026 23:15:21 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Sat, 26 Dec 2026 23:15:21 GMT
LABEL org.label-schema.build-date=2026-12-16T21:07:15.013Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=1e510e990c6df8f95c4e1eedad96981bf004301c org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.27 org.opencontainers.image.created=2026-12-16T21:07:15.013Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=1e510e990c6df8f95c4e1eedad96981bf004301c org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.27
# Sat, 26 Dec 2026 23:15:21 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Sat, 26 Dec 2026 23:15:21 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Sat, 26 Dec 2026 23:15:21 GMT
USER 1000
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f1dc969ca3881059e24948597e728cd7dfacbd47ac54aa3a60854e077c112be`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 9.4 MB (9417393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bf16ce7dec5f210d0aac13a45b145bbb331642fa5dac3d374112e250c809b5b`  
		Last Modified: Sat, 26 Dec 2026 23:16:42 GMT  
		Size: 407.3 MB (407311100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6671ecc96c0a8ee0e9e2d6aa496b90ff01b9ecf47d6d0d6b080d3eb8e8976a3`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f15894911d70fe4fdcfdc635c686a8c4109cc60a933fb54834a48cdf2f82b55`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 16.5 MB (16460476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3a01cb14311e7e7fb7b1e67927d9970f52e65b5b48eaa31e99d0d73614a76e7`  
		Last Modified: Sat, 26 Dec 2026 23:16:35 GMT  
		Size: 5.2 KB (5237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7482147a59369bba417a47a373e7051caec83b9277f61f0f83157ce28f3275e`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7c5b74182f04283c19a98831848bfea161c0735daf77b6c9f5375c3a056114e`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2a25799915f477a8684c83240ea4f0e640295d554af96e669810a6a28e261f5`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 4.8 KB (4825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0af67b955fcd458c2713a90fe222c5d161a567449c2166fd7e2acadd2c091055`  
		Last Modified: Sat, 26 Dec 2026 23:16:37 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cead145202ce68a3fed9b17fba775b7e8fd70c256c388860158fb5d1cc575bd0`  
		Last Modified: Sat, 26 Dec 2026 23:16:37 GMT  
		Size: 161.7 KB (161735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a985c9e468ea46857b0d1ae1dfecdc2171d73139426b9e10392bed2e05019888`  
		Last Modified: Sat, 26 Dec 2026 23:16:37 GMT  
		Size: 1.2 KB (1223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.27` - unknown; unknown

```console
$ docker pull kibana@sha256:5b34f2defd2d35f8dafacedb9a76e6502e6c9c32361ba750a1c9b5e5f7f88b04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4871699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0eec55bfb3ac5ec266274ab3af39dece8b2e72113fa5d2f13fa9a908b8f86351`

```dockerfile
```

-	Layers:
	-	`sha256:8e458d3d7522ba57c81cc7635e088633185634bef801e4901f7ac743f4411521`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 4.8 MB (4830784 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa30c5a7c25d98a49ff4c959b02f1ecaabc9f01200006b0fd6699da90b331bc0`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 40.9 KB (40915 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:8.19.27` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:652f712e34db4b99a2a44bcb546c1588f8cf6021446880b44cccc15cc1784d2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.1 MB (475105175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e9f55a323ba5fffe53e73acc71a8f3149e0cadad1a12f280f469d01a37ee76c`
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
# Sat, 26 Dec 2026 23:12:06 GMT
EXPOSE map[5601/tcp:{}]
# Sat, 26 Dec 2026 23:12:06 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:18:23 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
RUN fc-cache -v # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
WORKDIR /usr/share/kibana
# Sat, 26 Dec 2026 23:18:24 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:18:24 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:18:24 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:18:25 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Sat, 26 Dec 2026 23:18:26 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Sat, 26 Dec 2026 23:18:26 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Sat, 26 Dec 2026 23:18:26 GMT
LABEL org.label-schema.build-date=2026-12-16T21:07:15.013Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=1e510e990c6df8f95c4e1eedad96981bf004301c org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.27 org.opencontainers.image.created=2026-12-16T21:07:15.013Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=1e510e990c6df8f95c4e1eedad96981bf004301c org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.27
# Sat, 26 Dec 2026 23:18:26 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Sat, 26 Dec 2026 23:18:26 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Sat, 26 Dec 2026 23:18:26 GMT
USER 1000
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18222323464f3216268396a1939f53e3da555c1f0fd9e277aad8ac2dff5ec49`  
		Last Modified: Sat, 26 Dec 2026 23:19:56 GMT  
		Size: 9.4 MB (9435862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85bade04b98608855cd3e1be3da6dc022239dbde9603cd4ee0ab941e60daa7a0`  
		Last Modified: Sat, 26 Dec 2026 23:20:04 GMT  
		Size: 420.1 MB (420061506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7356aa1f9fc37f3a059de3ac34ac9b801d1e97331016d3712546957b8342a8cf`  
		Last Modified: Sat, 26 Dec 2026 23:19:55 GMT  
		Size: 9.1 KB (9097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf474d7f6a56982be289235ba0931dbf1849418c4422b378bb025a693f152d41`  
		Last Modified: Sat, 26 Dec 2026 23:19:57 GMT  
		Size: 16.5 MB (16460494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff0e1efa751dd49cff5e0d15b114d097dd01bf25d0ebeb68e46797a7eb884c94`  
		Last Modified: Sat, 26 Dec 2026 23:19:56 GMT  
		Size: 5.2 KB (5234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64da21cf7e41810c2b004aceb115b4e59c685b9fb35b7dc12f880a239d1a308b`  
		Last Modified: Sat, 26 Dec 2026 23:19:58 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30bcf784087f59f65ae779b55af3a2d7c5745eeceef22a5b430b3b78c625c129`  
		Last Modified: Sat, 26 Dec 2026 23:19:58 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b987e1923cf653bf21ea5bff56b37511bce87ef1966c850ed678c0fbc5381996`  
		Last Modified: Sat, 26 Dec 2026 23:19:58 GMT  
		Size: 4.8 KB (4824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c8dbcd30a1e83495c82c4c1db9ee61c7a3fa3e164091f99a159761df55dff2e`  
		Last Modified: Sat, 26 Dec 2026 23:19:59 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a52d4f13b1320f3b26c9e9d777d08ed463ecc0cc805f8462f1e1eae0c04e8803`  
		Last Modified: Sat, 26 Dec 2026 23:19:59 GMT  
		Size: 158.3 KB (158261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aff3071b227c85a128abebc51c04e097893df7f400d8c823fbb0dadd4726213`  
		Last Modified: Sat, 26 Dec 2026 23:19:59 GMT  
		Size: 1.2 KB (1223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.27` - unknown; unknown

```console
$ docker pull kibana@sha256:118d268e66b8bbd98a85cad0d3f805c80e62afa6b33857d8d0894a98eacf683e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4873010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0c1c9da5fc9ccc42996c21113ac5134e6a875ad29d0011d95e0382784163950`

```dockerfile
```

-	Layers:
	-	`sha256:9e89a9d2c8c25d25f9c67bcd8eaf1dc9a39c6f404fa11ef75b663721bfea9c7c`  
		Last Modified: Sat, 26 Dec 2026 23:19:56 GMT  
		Size: 4.8 MB (4831848 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90d63c173178cbe57ca613bf36b450a787c5e4d29f94cee0e097df0e828409ba`  
		Last Modified: Sat, 26 Dec 2026 23:19:55 GMT  
		Size: 41.2 KB (41162 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.9`

```console
$ docker pull kibana@sha256:c4a719798f831efa4f7945132557caf2e1c4d2553ca3c05bc51864053c7554c9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.9` - linux; amd64

```console
$ docker pull kibana@sha256:d28c70dde95e6555c6895816ad4af0abe215cc0b90ea3d2f593b95fb03753c3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **541.6 MB (541624422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c7236cbeaa12863169e5152599b2a2c583ed2689cfd58d7e9efe6d8342a1023`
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
# Sat, 26 Dec 2026 23:07:04 GMT
EXPOSE map[5601/tcp:{}]
# Sat, 26 Dec 2026 23:07:04 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Sat, 26 Dec 2026 23:15:00 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Sat, 26 Dec 2026 23:15:00 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:15:00 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Sat, 26 Dec 2026 23:15:00 GMT
RUN fc-cache -v # buildkit
# Sat, 26 Dec 2026 23:15:00 GMT
WORKDIR /usr/share/kibana
# Sat, 26 Dec 2026 23:15:01 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Sat, 26 Dec 2026 23:15:01 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:15:01 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:01 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Sat, 26 Dec 2026 23:15:01 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:15:01 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Sat, 26 Dec 2026 23:15:02 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Sat, 26 Dec 2026 23:15:02 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Sat, 26 Dec 2026 23:15:02 GMT
LABEL org.label-schema.build-date=2026-12-17T13:46:21.401Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T13:46:21.401Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Sat, 26 Dec 2026 23:15:02 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Sat, 26 Dec 2026 23:15:03 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Sat, 26 Dec 2026 23:15:03 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Sat, 26 Dec 2026 23:15:03 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Sat, 26 Dec 2026 23:15:03 GMT
USER 1000
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ebd90d12f0d64bf7bc6b888a1500c94a26d17e53de45252233d2f750a76c31e`  
		Last Modified: Sat, 26 Dec 2026 23:16:45 GMT  
		Size: 20.0 MB (20001014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:841925abd65f6b08d0ecb27802eaede3630c185337bc217cbc7c2ef522b83d79`  
		Last Modified: Sat, 26 Dec 2026 23:16:53 GMT  
		Size: 464.4 MB (464435619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca0fd687eecf01c7b260be771219f2d4ef9afda72b938ac2d21af1892ce5a66c`  
		Last Modified: Sat, 26 Dec 2026 23:16:44 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:999cee2d5ace09a58827a35722e89d08719820112bf8dcb0080ec7e94c8753c9`  
		Last Modified: Sat, 26 Dec 2026 23:16:45 GMT  
		Size: 16.5 MB (16460489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99cecf7ae9043bf0e8988ab276329619a82e233531d26004bdda00480c63672d`  
		Last Modified: Sat, 26 Dec 2026 23:16:45 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7bea8da641aeb0ea57641f1ba02b875128ec4bbfa0c926aeba35910b4418536`  
		Last Modified: Sat, 26 Dec 2026 23:16:46 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674e5740fb1b76ab00197a1d9825b379ec49ea946a381fb0ab1fc486febf8620`  
		Last Modified: Sat, 26 Dec 2026 23:16:46 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86b055f9a59d3a2f51bc495ec18661e6b94f2dc35f7387569a7805e1747bc767`  
		Last Modified: Sat, 26 Dec 2026 23:16:46 GMT  
		Size: 5.0 KB (5012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c74f73139354049e53ceb77899f50556a0aad266c42cd3320d4eb4321c9582`  
		Last Modified: Sat, 26 Dec 2026 23:16:47 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5e6f3dd33c94fc473cfca7e5166b9b09083bc07241a8b499961d55cee08ca52`  
		Last Modified: Sat, 26 Dec 2026 23:16:48 GMT  
		Size: 74.5 KB (74537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f20d797e09f745a276ff227d2790617a130459f83e7ca6c50574a76cd391803e`  
		Last Modified: Sat, 26 Dec 2026 23:16:48 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:030d5d65d433a9db8f6b95be76d200e1943c7e76089a0066cb210aaa689d108a`  
		Last Modified: Sat, 26 Dec 2026 23:16:49 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.9` - unknown; unknown

```console
$ docker pull kibana@sha256:fc2da13e22e547f355a40cbfdc124f124d0382dc42423cef7c5e1769d256474b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6158263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e74313d99a933e33bfd99713dfca28421eeccde7d19881ff168ceab48267bbf`

```dockerfile
```

-	Layers:
	-	`sha256:e0f60d94d165ab8e5c6553079f4f224dd3052ff6888fa3f345bf7a84fc0d8e91`  
		Last Modified: Sat, 26 Dec 2026 23:16:44 GMT  
		Size: 6.1 MB (6115009 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c624fd30c9c7a372c5a38708036d991fc0b52fb7e29bf076a1bb913d7de4e4ff`  
		Last Modified: Sat, 26 Dec 2026 23:16:44 GMT  
		Size: 43.3 KB (43254 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.9` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:b14bf89ddb2de7bb354941b44f766576cdea8cb29142d07bff08102c316a6ae8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **552.4 MB (552353228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51beee43d51169e3987c0e3ed17567ed4dbc0105ef3a072f904e09a6ccca9e9d`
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
# Sat, 26 Dec 2026 23:12:05 GMT
EXPOSE map[5601/tcp:{}]
# Sat, 26 Dec 2026 23:12:05 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Sat, 26 Dec 2026 23:18:05 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Sat, 26 Dec 2026 23:18:05 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:18:06 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Sat, 26 Dec 2026 23:18:06 GMT
RUN fc-cache -v # buildkit
# Sat, 26 Dec 2026 23:18:06 GMT
WORKDIR /usr/share/kibana
# Sat, 26 Dec 2026 23:18:06 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Sat, 26 Dec 2026 23:18:06 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:18:06 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:18:06 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Sat, 26 Dec 2026 23:18:06 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:18:07 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Sat, 26 Dec 2026 23:18:07 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Sat, 26 Dec 2026 23:18:08 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Sat, 26 Dec 2026 23:18:08 GMT
LABEL org.label-schema.build-date=2026-12-17T13:46:21.401Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T13:46:21.401Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Sat, 26 Dec 2026 23:18:08 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Sat, 26 Dec 2026 23:18:08 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Sat, 26 Dec 2026 23:18:08 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Sat, 26 Dec 2026 23:18:08 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Sat, 26 Dec 2026 23:18:08 GMT
USER 1000
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d8c0f39699f51e9058a39345b017edcfb4fbaf2f22a39f3192cc729e03aa75b`  
		Last Modified: Sat, 26 Dec 2026 23:20:05 GMT  
		Size: 19.9 MB (19943692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a047119675cd25b93e6b2c2f617c730d5728af92ab45df8b17a5d07b704e446e`  
		Last Modified: Sat, 26 Dec 2026 23:21:57 GMT  
		Size: 477.1 MB (477102620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d977ffa655ce5720f6448d9ad2a2e600d8c753b6a00fa2a031cd55d43d900270`  
		Last Modified: Sat, 26 Dec 2026 23:20:03 GMT  
		Size: 9.1 KB (9099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1570f5ef51dc75d966a49e0b3888e24aed5a9373aae18bcd9acb9a6f10544f36`  
		Last Modified: Sat, 26 Dec 2026 23:20:04 GMT  
		Size: 16.5 MB (16460492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6861ec558ea4c069db0d3fe258732dcbd07d8a5d9c96e48bc3b9f186c0443892`  
		Last Modified: Sat, 26 Dec 2026 23:20:04 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcd04698ae780801e5d71b6be7a46e7f5f055e5ed06dde1065cb99f5fa8ee45d`  
		Last Modified: Sat, 26 Dec 2026 23:20:06 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0780e688022d65d90c551b7f97faacb0a39450d5685f7131b3992dd6600cbf25`  
		Last Modified: Sat, 26 Dec 2026 23:20:06 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff94721a89cf3ad37e6cdb7bd2e2e22e0951bdd428c30440543985b1fa492fcf`  
		Last Modified: Sat, 26 Dec 2026 23:20:06 GMT  
		Size: 5.0 KB (5010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7c1f6345bb68724998d7be523d0d7cdc16acac4dc9ace15da1dfa4c4ee8ac56`  
		Last Modified: Sat, 26 Dec 2026 23:20:09 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c534c058c6e16fa45e63ee9c539849513a179f908e14e347e6a8209c0cd05e`  
		Last Modified: Sat, 26 Dec 2026 23:20:12 GMT  
		Size: 73.5 KB (73544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60272bd609b1e2db739fd89aa3a246f41fca8e36d29f0572e4f303519468b23`  
		Last Modified: Sat, 26 Dec 2026 23:20:12 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55c5a15d1c6cb761bdd66bbf027065cc587c59b6ab9a8a00d69a125a93bdaa84`  
		Last Modified: Sat, 26 Dec 2026 23:20:20 GMT  
		Size: 1.7 KB (1707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.9` - unknown; unknown

```console
$ docker pull kibana@sha256:04821c5b6daeb3db11ffa211eb4515764c35fd829615b6551cd9c3e6456ae402
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6154498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77cb6e3a3f6be62b982af48c654f4ac15020062337bb670ca0d55a485753280f`

```dockerfile
```

-	Layers:
	-	`sha256:85f0da520db32922eafc433c37a3713f5fb641204a19587c38e334ca43c5590d`  
		Last Modified: Sat, 26 Dec 2026 23:20:03 GMT  
		Size: 6.1 MB (6110987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e10631baad00ed7e1c006e6ede5aa48e5c5620de7e54fbfb2010809301218bc7`  
		Last Modified: Sat, 26 Dec 2026 23:20:03 GMT  
		Size: 43.5 KB (43511 bytes)  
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
