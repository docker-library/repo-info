## `odoo:latest`

```console
$ docker pull odoo@sha256:839a056252415d56c130ac520c2fdb0cca2d851ad6c9d5f5eccce94f047aa5be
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
$ docker pull odoo@sha256:ca8446e1fd474bce0717722c55eb063f1de77f488e9dd02cdfd0b6a87c952fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **818.4 MB (818424308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30076cf31403b3373088ad114be716a0eccc6f83bb0654ad31bcc88879821969`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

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
# Sat, 26 Dec 2026 22:57:36 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:57:36 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:57:36 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:57:36 GMT
ARG TARGETARCH=amd64
# Sat, 26 Dec 2026 22:57:36 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:57:50 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:52 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:00:52 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:02:22 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:02:23 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:02:23 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:02:23 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:02:23 GMT
USER odoo
# Sat, 26 Dec 2026 23:02:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:02:23 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae8bd362a6879097c6d7c4fd45bf079e635a99cb44760cf56a365fa344d9d99d`  
		Last Modified: Sat, 26 Dec 2026 23:04:23 GMT  
		Size: 238.8 MB (238758726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37db5fe7e2b0d5e3c5f36314c8e29aa792ea589caea35c5e24c7e49c440f4cb7`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 16.7 MB (16675165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b729b78cc2e484b9214e771046f7dc1552562d553b97d3d95159447bb1bbcee`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 886.1 KB (886125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61cbbc75c71b8dd0a448d2eacad2a14ffab1e7d2c89f342b55b33f1091e4b7ea`  
		Last Modified: Sat, 26 Dec 2026 23:04:28 GMT  
		Size: 532.3 MB (532305700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22329c1c02fb9315fbf12b59b76c72373e4587399d5f5191b9c77d8c028232c4`  
		Last Modified: Sat, 26 Dec 2026 23:04:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d83a845260a29ff4c9eadcc7ad5b7083c49dd60c9ff9e0c0305fcc644bf9e1e`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5246416971a6cb5931a3ce538127bbb8b1b9f476a35cfb1301dfa9b4cae35330`  
		Last Modified: Sat, 26 Dec 2026 23:04:17 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b610d176095a3d6557cef3db3b30ad439a1bdbe3fcff4f44c29fea9d3fccc897`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:3e7398efa89e64da42221ce6d55e952c26b4d387318af123f7c5bb03d331ef6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56732678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9bf044f494979ce925f65177500ab42b201074c239acde9edc2cacf41711d4b`

```dockerfile
```

-	Layers:
	-	`sha256:1af513634000b7f195a192475beeff819411ad811ff7832cfdef053eecab64e7`  
		Last Modified: Sat, 26 Dec 2026 23:04:18 GMT  
		Size: 56.7 MB (56705187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25319b5a79ecb15bec8249ddea256db3d08d40718cc96ac56e649b4901d1545a`  
		Last Modified: Sat, 26 Dec 2026 23:04:14 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:43bf5ab3110073c10c42846589e0221e5ef130021919533f80f0abcbcd7db4b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **814.9 MB (814876221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5da64f49d237a7414163d5f064ff8fb1a90edd9e8588ac2aee68238b962d9de2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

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
# Sat, 26 Dec 2026 22:59:31 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 22:59:31 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 22:59:31 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 22:59:31 GMT
ARG TARGETARCH=arm64
# Sat, 26 Dec 2026 22:59:31 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:02:26 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:02:26 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:04:02 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:04:03 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:04:03 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:04:03 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:04:03 GMT
USER odoo
# Sat, 26 Dec 2026 23:04:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:04:03 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c16af4b6d25f2b3cf1dd5b78c2fc2afd6f4a930056dedd33b9029ced5105101e`  
		Last Modified: Sat, 26 Dec 2026 23:06:38 GMT  
		Size: 236.2 MB (236227522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f2f364c9c88de722f63ef0d0f3cc3dada7f4679d4185cb212d4b199a16f69b`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 16.6 MB (16620197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c590b1190449dd8a05aed5c0d7b7d13a355faf2b482424e2dc8375f64bb1827`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 886.1 KB (886131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a68b162422a1daf2e4807a759f75afdabd96b9306fe9dc2083e2cad05bd259`  
		Last Modified: Sat, 26 Dec 2026 23:06:43 GMT  
		Size: 532.2 MB (532171892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733073bdb8e555e8d2f2d9d7447e3b1f971e8380bca36a0ac14ad83dde9a772c`  
		Last Modified: Sat, 26 Dec 2026 23:06:31 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a642edc2fb6ede7da9c8c301c1037cfbfacc93af6dcf09a3c66b325b0527ea7`  
		Last Modified: Sat, 26 Dec 2026 23:06:32 GMT  
		Size: 565.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67228c42ff90f31b3203019ba54b23f74ca6f2973ae7f70be63ba0ffdb7c57ed`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 605.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223e38dee2624a8f8169949c722e545b77169f631bfa49071ff0c2f416aee9e2`  
		Last Modified: Sat, 26 Dec 2026 23:06:34 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:88a3d14ff03939f08d81f6f78173fff28be1f49b19e12cd8677f6c87c87e7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56740126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e281ec43f32f1532a1fc322467f5be59723ea6ba5be22cc4ba8b37af1f45cc01`

```dockerfile
```

-	Layers:
	-	`sha256:0917cce390189009a0896712331aef2fdcbff8f24e77e0d61666e8ec4180611a`  
		Last Modified: Sat, 26 Dec 2026 23:06:33 GMT  
		Size: 56.7 MB (56712471 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6d3b5cda2ec8de24894f4f086af8528fa2e0bb91ab1c52fe5652a4622dda17`  
		Last Modified: Sat, 26 Dec 2026 23:06:30 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; ppc64le

```console
$ docker pull odoo@sha256:5c57ef14045dc80ccd06c0d28978e63953ad9571f2e1581e83084d7bb57fc13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.1 MB (835054855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe49eed82cc52b47bacc1b2483880c4b85059d771240238a4c52c4ed8213b4e0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:18:13 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Sat, 26 Dec 2026 23:18:13 GMT
SHELL [/bin/bash -xo pipefail -c]
# Sat, 26 Dec 2026 23:18:13 GMT
ENV LANG=en_US.UTF-8
# Sat, 26 Dec 2026 23:18:13 GMT
ARG TARGETARCH=ppc64le
# Sat, 26 Dec 2026 23:18:13 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Sat, 26 Dec 2026 23:18:40 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:45 GMT
ENV ODOO_VERSION=20.0
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_RELEASE=20261223
# Sat, 26 Dec 2026 23:22:45 GMT
ARG ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
# Sat, 26 Dec 2026 23:25:49 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Sat, 26 Dec 2026 23:25:50 GMT
COPY ./entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261223 ODOO_SHA=e9bd545aa296e8a6bc9ea5b9d246b64d255aab9c
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Sat, 26 Dec 2026 23:25:51 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Sat, 26 Dec 2026 23:25:51 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Sat, 26 Dec 2026 23:25:51 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Sat, 26 Dec 2026 23:25:51 GMT
USER odoo
# Sat, 26 Dec 2026 23:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:25:51 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3ecf7870cc26ff03fb769d62cbc7e52ed902e66013b388711b33d6cd5bd6ea`  
		Last Modified: Sat, 26 Dec 2026 23:30:18 GMT  
		Size: 249.4 MB (249407293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:452572316bb2cb2ee5e9a32f890595a6032198a0adef177df2c6a0a590e9437c`  
		Last Modified: Sat, 26 Dec 2026 23:30:09 GMT  
		Size: 17.3 MB (17345440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc081c6dbc95480dcf8831b5ddda92dc65c46d4963c5223d176c815363d97778`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 887.1 KB (887084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b34fe80b988a23973b6037db72d271e0e899571269cc47fb04841e1543af32`  
		Last Modified: Sat, 26 Dec 2026 23:30:52 GMT  
		Size: 533.0 MB (533001497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba696cda8b4d678b363d568fa6d26c08a983b1125fd64366d28438299af71409`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 718.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4f5b50caa5c0b5bd468f1204242b13fc76ce7650fc29adb6867ba609344e8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27809b9541011221930b4977e15f718a13194a8287ed9e5753699654d2e0c6b7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81faf5c4080ed46a184d98b0d33bfc3e0e80260b917659426fe263c1e2c9c8e`  
		Last Modified: Sat, 26 Dec 2026 23:30:42 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:eb71b08d8081b7324e413c976bf0b577ff45faf32fb7aeec8a96f584269dcf19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56741110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d45fc4ad24b3e08a2cb7ebf975c35e27efaad303b83c56c6fd7e911711fc69e6`

```dockerfile
```

-	Layers:
	-	`sha256:4e5f445019ed672a0830af7c0ce29233836017f84b388a23624734d4a1427286`  
		Last Modified: Sat, 26 Dec 2026 23:30:43 GMT  
		Size: 56.7 MB (56713557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffdd4f6e3ca568222b0003ca08f906a3484852fdbf0fd5a665598c726595b4d7`  
		Last Modified: Sat, 26 Dec 2026 23:30:41 GMT  
		Size: 27.6 KB (27553 bytes)  
		MIME: application/vnd.in-toto+json
