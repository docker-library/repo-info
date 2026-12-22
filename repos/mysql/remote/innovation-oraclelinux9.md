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
