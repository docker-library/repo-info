<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `mysql`

-	[`mysql:26`](#mysql26)
-	[`mysql:26-oracle`](#mysql26-oracle)
-	[`mysql:26-oraclelinux9`](#mysql26-oraclelinux9)
-	[`mysql:26.10`](#mysql2610)
-	[`mysql:26.10-oracle`](#mysql2610-oracle)
-	[`mysql:26.10-oraclelinux9`](#mysql2610-oraclelinux9)
-	[`mysql:26.10.0`](#mysql26100)
-	[`mysql:26.10.0-oracle`](#mysql26100-oracle)
-	[`mysql:26.10.0-oraclelinux9`](#mysql26100-oraclelinux9)
-	[`mysql:26.10.0.1`](#mysql261001)
-	[`mysql:26.10.0.1-oracle`](#mysql261001-oracle)
-	[`mysql:26.10.0.1-oraclelinux9`](#mysql261001-oraclelinux9)
-	[`mysql:8`](#mysql8)
-	[`mysql:8-oracle`](#mysql8-oracle)
-	[`mysql:8-oraclelinux9`](#mysql8-oraclelinux9)
-	[`mysql:8.4`](#mysql84)
-	[`mysql:8.4-oracle`](#mysql84-oracle)
-	[`mysql:8.4-oraclelinux9`](#mysql84-oraclelinux9)
-	[`mysql:8.4.13`](#mysql8413)
-	[`mysql:8.4.13-oracle`](#mysql8413-oracle)
-	[`mysql:8.4.13-oraclelinux9`](#mysql8413-oraclelinux9)
-	[`mysql:8.4.13.1`](#mysql84131)
-	[`mysql:8.4.13.1-oracle`](#mysql84131-oracle)
-	[`mysql:8.4.13.1-oraclelinux9`](#mysql84131-oraclelinux9)
-	[`mysql:9`](#mysql9)
-	[`mysql:9-oracle`](#mysql9-oracle)
-	[`mysql:9-oraclelinux9`](#mysql9-oraclelinux9)
-	[`mysql:9.7`](#mysql97)
-	[`mysql:9.7-oracle`](#mysql97-oracle)
-	[`mysql:9.7-oraclelinux9`](#mysql97-oraclelinux9)
-	[`mysql:9.7.4`](#mysql974)
-	[`mysql:9.7.4-oracle`](#mysql974-oracle)
-	[`mysql:9.7.4-oraclelinux9`](#mysql974-oraclelinux9)
-	[`mysql:9.7.4.1`](#mysql9741)
-	[`mysql:9.7.4.1-oracle`](#mysql9741-oracle)
-	[`mysql:9.7.4.1-oraclelinux9`](#mysql9741-oraclelinux9)
-	[`mysql:innovation`](#mysqlinnovation)
-	[`mysql:innovation-oracle`](#mysqlinnovation-oracle)
-	[`mysql:innovation-oraclelinux9`](#mysqlinnovation-oraclelinux9)
-	[`mysql:latest`](#mysqllatest)
-	[`mysql:lts`](#mysqllts)
-	[`mysql:lts-oracle`](#mysqllts-oracle)
-	[`mysql:lts-oraclelinux9`](#mysqllts-oraclelinux9)
-	[`mysql:oracle`](#mysqloracle)
-	[`mysql:oraclelinux9`](#mysqloraclelinux9)

## `mysql:26`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oracle`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oraclelinux9`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oracle`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oraclelinux9`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oracle`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oraclelinux9`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oracle`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oraclelinux9`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oracle`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oracle`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oraclelinux9`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oracle`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oraclelinux9`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oracle`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oraclelinux9`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oracle`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oraclelinux9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oracle`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oraclelinux9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oracle`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oraclelinux9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oracle`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oraclelinux9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oracle`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oraclelinux9`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:latest`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:latest` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:latest` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oracle`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oracle`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oracle` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oraclelinux9`

```console
$ docker pull mysql@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5e60d95b45a56d030c67afb4510ab8d22cd8f6d2e6c8acb1b514db6b235163d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291955609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:375884e816a15fca795f220c110e552d22cf89cf7608a58c62a009d10c0f64e0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:22 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:22 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:02 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:03 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:45 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:37 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:37 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:37 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e2fdba4e563705c2efa850a9a371cd550ada0dcd42547f8d7850172528b17d`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be421b3e1e6268019d6aca77a8b0597ac8437cabfe10e413ee96da35e23ff3db`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 783.6 KB (783555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95134a50b532cf9a48db27b35fd9c086c29232d67aec2e04b720d0e3abf07e05`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 6.2 MB (6184965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499407d8569c29c6cd3393abce78cb978dd0a929dfcb2dad7262ab996321c0aa`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919e19fc811ef4bfee54ce5a1ec36714329331a88f8d486eb3b54e974973b692`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b643632af65a912c68c1b2a6a08d5dfed1b83531f0e067c9f006aa37dad24090`  
		Last Modified: Tue, 22 Dec 2026 02:13:05 GMT  
		Size: 63.8 MB (63777695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c6430fad457f42551e1442b0f11c4fd57cfe1bea49c7f07dde400a0be6f785`  
		Last Modified: Tue, 22 Dec 2026 02:13:03 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166ccfee1d3bf2ff62a5b049424d0fc899a631311e5a274829b99c97d91aed57`  
		Last Modified: Tue, 22 Dec 2026 02:13:08 GMT  
		Size: 181.2 MB (181241603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55aeacc2f01c01ab7bd2cd8979b1abb6b0279050f2040a0f2bfd695e39f28225`  
		Last Modified: Tue, 22 Dec 2026 02:13:04 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:000f8c4a42211792a589821a735a7a93423decaa134c6b110f3ac389f7668ddc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5413639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50759f79c654b067c9af598afce5137155e4d3fe63a01442b331753fe2cf995`

```dockerfile
```

-	Layers:
	-	`sha256:c6ffa9b19f309b474c81c1d070ed8287957e1e22e62653d49448d3e66046ab75`  
		Last Modified: Tue, 22 Dec 2026 02:13:02 GMT  
		Size: 5.4 MB (5377360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f7f3d424dd5dcb1a411ea258fd17727b61d1608ee4c20195697fa20e843fe0f`  
		Last Modified: Tue, 22 Dec 2026 02:13:01 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:00546d562fc7c6c489486665d8e843a4cdf0b0f30096164c60816506efaa1224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288368451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18fde0c110a202b34ef54023dad3f228c55e6ed9f48b7d14b0e3782aafb07852`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_MAJOR=innovation
# Tue, 22 Dec 2026 02:11:06 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:11:07 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:56 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Tue, 22 Dec 2026 02:12:57 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:57 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:57 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c5c73aeec85f93d5e60284f857015a51789ca19840f821ca0939bd1d6653c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.8 MB (5804227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccfbfb8b2fa6ddcfa5abaae7ffcf2310e44a963bdb8fff4aec9f7ab03882c8a5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52608925dbbe61d043f2bc48671c4d26f9e5132a7aac868010a90534188e2377`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eed33ea0a6fff5c468ec0e4a36f39377343d15be8e46981d9a2c8b88a484265`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 63.8 MB (63805044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b4c11ca884b1f0d9968e69abd1f0202ff6ec40e7dded8e1df1bd78790bffb1`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d5e67a9fdd6c46fd4447071876de351cc94f0f286a7dcf93a5258c382c6f4a`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 179.5 MB (179511483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6030d909646250864e1baa359666e67957008ac97c968ce6fdc940a68d2ad8a`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c4e2f6ff747d0837b5f811babacfb204291f2eadf4acdff15d32092dc03efb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c440c14512d987bf06fd1921b90da57139f4491323acfb0e22b0095c1545e0`

```dockerfile
```

-	Layers:
	-	`sha256:8d089305ac3a084aa660a96bdabe39b11fc0a9670929c7126391178b5c447a9c`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 5.4 MB (5375869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f6b5545ba3086cbe2eb9bdb77ffb533240473858527a19956abb43d77918809`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json
