## `odoo:latest`

```console
$ docker pull odoo@sha256:de237d2dcc399adff4ed49efedc85acd3e70aaac0c54ae12345ceb29b63632fe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:latest` - linux; amd64

```console
$ docker pull odoo@sha256:15192b2aef3ad848fe170e80720377d031785a092b07899a28165053b4d5f3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **810.2 MB (810203888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2be01632cc73c86e3b7e2cfc06d13159ef10a73f85ac4e612281a59282bee6b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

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
# Wed, 02 Dec 2026 05:18:17 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:17 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:17 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:17 GMT
ARG TARGETARCH=amd64
# Wed, 02 Dec 2026 05:18:17 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:22 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:29 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:29 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:38 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:38 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:38 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632ef364864aeb390a32b20307a68d44792cedb5f1c5d48aa5657be56c3893df`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 241.1 MB (241138044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b739df082a56d1f0c70542c55f6561d522c4813d7aac6340fa29ea71fe2575`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 14.2 MB (14228542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223d4aa2ebb8fd1d56ab959ac7929924c199fb8cf3c63fb7543b77338cb8e3c2`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 882.1 KB (882140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c59efce174c8de40937c056b8f4bbae2442b72a8178da8643711d047e19d73`  
		Last Modified: Wed, 02 Dec 2026 05:22:37 GMT  
		Size: 524.2 MB (524158574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21de591239e6166704fa89c1424be761637aac255466a67fdbce1938c3a28930`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 719.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d661c1af46dd6b8406a6476a15c2e462b89027a239247c6ec0da5028310b82`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c5f038d3416ea6a4dc637095d9a90c0faf7e33d15206c2ef7ead4db466d6c4`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdedfe7056e8aa0124b0db447c26998d433bf5c1ba31b755448d0e4423946b09`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:6d108dd385f5450538d0d803911b4eed12f759e082614e72d2424f93889ca4f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55611235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b7b8291301a13dc37ba966886eabea81fa084396e38147564419eeff9d06c1a`

```dockerfile
```

-	Layers:
	-	`sha256:7d54305c0e5476a623d464f5793af26adee2b48ad5e33f39904bece5808eed1a`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 55.6 MB (55583744 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63fcc4cb8ca0f37ff9f862458cd7266034dda25f82715224bd3b912b8e0122e8`  
		Last Modified: Wed, 02 Dec 2026 05:22:22 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:936ef857838666ee4bb647f2caff0cf59d8002291e5a635d2a6f5aa35706d811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **806.5 MB (806516488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a1cd1b8990a8130c4f5f960dd1592d02149f541264e7b985410580802ee2b2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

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
# Wed, 02 Dec 2026 05:18:00 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:18:00 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:18:00 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:18:00 GMT
ARG TARGETARCH=arm64
# Wed, 02 Dec 2026 05:18:00 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:18:07 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:08 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:19:08 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 05:20:23 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 05:20:24 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 05:20:24 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 05:20:24 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 05:20:24 GMT
USER odoo
# Wed, 02 Dec 2026 05:20:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:24 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba19eaf9c99d1a990a9afd244c263b9e2f2923e00cf0e505efbc5764b66be20`  
		Last Modified: Wed, 02 Dec 2026 05:22:31 GMT  
		Size: 238.5 MB (238472561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe9609dafb3f054e5fe8216d162b62143fd72f0d055a98ad5507a30ad216044`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 14.2 MB (14206459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9880b13570dd06fa237627822e76480db804abf05becf95c1202a82519c905`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 882.2 KB (882157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c614ba7d222a4fb580eb6d42f783f2120acdcb199ac5dd8ed334fb7b70556e8d`  
		Last Modified: Wed, 02 Dec 2026 05:22:36 GMT  
		Size: 524.0 MB (523988166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e815d5f11c4bb8c9ed36220d56c24be6e0dbb4731c277abb70e92f5117ed84da`  
		Last Modified: Wed, 02 Dec 2026 05:22:24 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd47cd3bed7e11dba748b280779e146497f267d7f81a0f297ba63f823abb4b6`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e44df69f2b7fdbd52e665bdf784b6a27a2e3a1f9069ae9ac339908d45aa9c72`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 607.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9539dee8d949edac976c7e72ec690a4014336c3366f75b7a39a89a02667bfbb6`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:7309fa7e28040f2668ae69c60055994d34652825fdd1bb019a0e853ce61c841c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55618683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77fdf57f4efbd11d34d35cb17a32da5ad4055ba54d8c70bc3fa0feed055f7dd7`

```dockerfile
```

-	Layers:
	-	`sha256:9d6ab7291bd9a01edce573cd52d9ff365a849af47572a6d8d305aba725d59ff0`  
		Last Modified: Wed, 02 Dec 2026 05:22:26 GMT  
		Size: 55.6 MB (55591028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f99f42629da7d9399d87202b0531756194fe361c6676cb236779489d3a27dbe1`  
		Last Modified: Wed, 02 Dec 2026 05:22:23 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; ppc64le

```console
$ docker pull odoo@sha256:a718590ea3110f061108e6bc71c61e1d20dc16361351c154db02d1f2cd762916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **827.0 MB (826977204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6169b6ed9c9e0a56569906b46209370d1db387b5da31e9408fbb5b737ff309e9`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:54:55 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 02 Dec 2026 05:54:55 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 02 Dec 2026 05:54:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 02 Dec 2026 05:54:55 GMT
ARG TARGETARCH=ppc64le
# Wed, 02 Dec 2026 05:54:55 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 02 Dec 2026 05:55:08 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:57:24 GMT
ENV ODOO_VERSION=20.0
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_RELEASE=20261123
# Wed, 02 Dec 2026 05:57:24 GMT
ARG ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
# Wed, 02 Dec 2026 06:00:34 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 02 Dec 2026 06:00:36 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261123 ODOO_SHA=fed17e66e7206a178795979673610508e2e34cac
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 02 Dec 2026 06:00:37 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 02 Dec 2026 06:00:37 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 02 Dec 2026 06:00:37 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 02 Dec 2026 06:00:38 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 02 Dec 2026 06:00:38 GMT
USER odoo
# Wed, 02 Dec 2026 06:00:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 06:00:38 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee226150282f106cb57cc66332332871c7190eb02e5c636033b1765d57e7c38`  
		Last Modified: Wed, 02 Dec 2026 06:05:03 GMT  
		Size: 252.1 MB (252080538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0fcb343768385e89d0a44670da6bf2e1733c839256c1d1087e3b6d3b3f97b5`  
		Last Modified: Wed, 02 Dec 2026 06:04:54 GMT  
		Size: 14.8 MB (14765182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d47a1f53d8fb5fc6eee2dd96de8e7f17ed5878a7df3be248685013c9fc7a13f6`  
		Last Modified: Wed, 02 Dec 2026 06:04:52 GMT  
		Size: 883.2 KB (883163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4424f297d05de52886292d34d45f8d5465f5a1cbdd5b7d93dd77c8d2d8431ae6`  
		Last Modified: Wed, 02 Dec 2026 06:05:28 GMT  
		Size: 524.8 MB (524835771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fd1f9d13375a8a4fa30b7df2aedea205b8f339ae441af698d87fdd0c0bf9fbc`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa5fdb7a50bd9f31550bd51dc0333116a4f68f5e673061cff38164fed8cf0205`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fbc0546a41d033f8635551b97528efd0b7d510c780a82c8db82113d7250b549`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f162462053483e475eeccbcc2546d9593931965137689172ac141b1c4c6af869`  
		Last Modified: Wed, 02 Dec 2026 06:05:18 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:e0365c39ad581d6ce46021a6d892a892e39974305a401b9d68240aac99f03e77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55619667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed1a41190704454ccc7262ba4610129ce917718856f766b2343fa17e858b7bc`

```dockerfile
```

-	Layers:
	-	`sha256:2f055174e61b0562c5bf369c66343b2c5846c48d52ea2c6812e67999482e2f0d`  
		Last Modified: Wed, 02 Dec 2026 06:05:19 GMT  
		Size: 55.6 MB (55592114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99e040ca1c303e3bfa5fc710eb1fadf40ce3d324c4eb7d6d67119a6dde70011f`  
		Last Modified: Wed, 02 Dec 2026 06:05:17 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json
