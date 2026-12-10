littleblackbox
==============

Database of private SSL/SSH keys for embedded devices


Dependencies
============

LittleBlackBox requires the OpenSSL, libpcap, and sqlite3 libraries:

    $ sudo apt-get install libssl-dev libpcap-dev libsqlite3-dev


Software bill of materials
==========================

[`sbom.cdx.json`](sbom.cdx.json) records the declared C libraries, the GNU
Autoconf version that generated `src/configure`, and SHA-256 hashes for the
configure script, bundled SQLite database, and manual page. The linker lets the
build environment select library versions. The SBOM therefore marks coverage as
incomplete for resolved library versions, transitive dependencies, and built
binaries. The database appears as a file hash.

The freshness check uses Python 3 and Git and runs without configuring,
building, or running LittleBlackBox:

    python3 scripts/sbom.py --check
    python3 -m unittest discover -s scripts -p test_sbom.py

When a tracked input changes, review its effect on the inventory, update its
SHA-256 entry in `scripts/sbom-inputs.json` (or add or remove the entry), and
update the library inventory in `scripts/sbom.py` if the declared libraries have
changed. Stage new inputs with Git before regenerating:

    python3 scripts/sbom.py


Installation
============

LittleBlackBox can be built and installed using the typical configure/make process:

    $ ./configure
    $ make
    $ sudo make install


Usage
=====

Check a remote host for a known SSL key pair:

    $ littleblackbox --host=192.168.1.1
    $ littleblackbox --host=192.168.1.1:443

Check a pcap file for SSL certificate exchanges that match a known SSL private key:

    $ littleblackbox --pcap=file.pcap

Listen on a live network interface for SSL certificate exchanges that match a known SSL private key:

    # littleblackbox --interface=eth0

Check a local SSL certificate to see if it matches any that have a known SSL private key:

    $ littleblackbox --pem=cert.pem

Search the database for a given hardware/firmware version:

    $ littleblackbox --search=hardware.vendor=linksys
    $ littleblackbox --search=firmware.vendor=dd-wrt

List of all valid table/column values for use with the --search option (requires sqlite3):

    $ sqlite3 lbb.db
    sqlite> .schema
    CREATE TABLE certificates(id INTEGER PRIMARY KEY, fingerprint TEXT, certificate TEXT, key TEXT, description TEXT);
    CREATE TABLE firmware(id INTEGER PRIMARY KEY, device_id INTEGER, certificate_id INTEGER, vendor TEXT, description TEXT);
    CREATE TABLE hardware(id INTEGER PRIMARY KEY, vendor TEXT, model TEXT, revision TEXT, description TEXT);

