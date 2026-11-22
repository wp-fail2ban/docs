.. _installation_docker:

Docker
======

Running WordPress in Docker separates two parts of the normal |WPf2b| path.
PHP is no longer running alongside the host's logging service, and traffic to
a published container does not normally pass through the host firewall's
``INPUT`` chain. |WPf2b| itself works in the same way, but its messages must
cross the container boundary to the host, and fail2ban's bans must act on
Docker's forwarding path.

The ordinary responsibilities do not change. WordPress produces security
evidence, the host logging service receives it, fail2ban decides when that
evidence warrants a ban, and the host firewall enforces the ban. Docker changes
the boundaries between those stages.

The first boundary is logging. On a conventional installation, PHP can send a
local syslog message to the host logging service. Inside a typical container,
that service and its local socket are outside PHP's filesystem. Docker commonly
captures a container process's standard output and standard error, but that is
separate from PHP making a local ``syslog()`` call. |WPf2b| can therefore
produce a message inside WordPress without that message reaching the host log
that fail2ban reads.

The second boundary is enforcement. With bridge networking and published
ports, incoming traffic is forwarded to the container rather than handled as
traffic for a service listening directly on the host. A normal fail2ban action
in ``INPUT`` can report an address as banned while the published WordPress
service remains reachable. For Docker's iptables backend, the ban belongs on
that forwarding path in ``DOCKER-USER``.

This page covers one common arrangement:

* Linux Docker Engine;
* WordPress/PHP in a container and fail2ban on the host;
* ordinary Docker bridge networking;
* HTTP and HTTPS exposed through Docker published ports; and
* Docker's iptables firewall backend, with its ``DOCKER-USER`` chain.

It does not cover fail2ban in a container, Swarm, Kubernetes, ``macvlan``,
``ipvlan``, host networking, or external firewall and networking arrangements.
Those paths have different logging or packet-filtering boundaries.

Install the plugin normally
---------------------------

Install and activate |WPf2b| using :ref:`installation_methods`; a special
Docker image is not required. The Docker-specific work starts when PHP must
send the plugin's syslog messages across the container boundary to the host.

Confirm that WP fail2ban produces the message
---------------------------------------------

Before debugging the connection to host syslog, establish that |WPf2b| is
producing the expected message inside the container. PHP's ``LOG_PERROR`` flag
copies each syslog message to standard error in addition to making the normal
syslog attempt. |WPf2b| passes :ref:`WP_FAIL2BAN_OPENLOG_OPTIONS` to
``openlog()``; its shipped value is ``LOG_PID | LOG_NDELAY``. Preserve those
flags and add ``LOG_PERROR`` for this diagnostic:

.. code-block:: php

   define(
       'WP_FAIL2BAN_OPENLOG_OPTIONS',
       LOG_PID | LOG_NDELAY | LOG_PERROR
   );

If the deployment already sets a different valid option mask, add
``LOG_PERROR`` to that mask instead of replacing its existing flags. Define the
constant using the normal placement described in
:ref:`configuration_how_settings_are_resolved`.

Trigger activity known to produce a |WPf2b| message, then inspect the
container's standard-error or log output. Seeing the message establishes that
|WPf2b| produced it inside WordPress before the host syslog path is examined.
``LOG_PERROR`` is diagnostic only; fail2ban still consumes the host log or
journal after that path is connected.

Container images do not all expose PHP worker standard error in the same way.
PHP-FPM or the container's process configuration can capture or redirect it,
so absence from ``docker logs`` is not conclusive until the image's handling of
worker output has been checked.

Connect PHP syslog to the host
------------------------------

The next boundary asks whether the message produced inside the container can
reach the host logging service. A Docker logging driver handles captured
standard output and standard error; configuring one does not redirect PHP's
local syslog calls to the host logger.

With ``LOG_PERROR`` enabled, the two outputs are:

.. code-block:: text

   WP fail2ban in PHP
       |-- LOG_PERROR --> container stderr                 diagnostic only
       `-- syslog() ----> host syslog socket
                          -> host log or journal
                          -> host fail2ban

Only the syslog branch is part of the enforcement path. The socket mount below
restores the local connection that PHP would have on a conventional host.

On a conventional Linux host where the active local syslog socket is
``/dev/log``, add this bind mount to the existing WordPress/PHP service:

.. code-block:: yaml
   :caption: Relevant addition to compose.yaml

   services:
     wordpress:
       volumes:
         - type: bind
           source: /dev/log
           target: /dev/log
           bind:
             create_host_path: false

This mounts an existing socket; it does not create or start a logging service.
Before recreating the container, confirm on the host that ``/dev/log`` exists
and is a Unix socket, for example with ``test -S /dev/log``. The long Compose
syntax and ``create_host_path: false`` prevent a missing socket from being
silently replaced by a directory.

The host path is not universal. On a systemd host, ``/dev/log`` is commonly
provided by ``systemd-journald-dev-log.socket`` and may resolve to
``/run/systemd/journal/dev-log``; another syslog implementation can use a
different local socket. If the host's active socket is elsewhere, use that
absolute path as ``source`` but keep ``target: /dev/log``, where the Linux PHP
runtime expects the local logger. Confirm the socket and its permissions from
inside the recreated PHP container before testing |WPf2b|.

The resulting enforcement path is:

``WP fail2ban in PHP -> host syslog socket -> host log or journal -> host fail2ban``

Use :ref:`operating_logging` and :ref:`operating_syslog` to select facilities,
configure file or journal routing, and diagnose a message that does not reach
the host source.

Install the filters on the host
-------------------------------

Once the host receives the messages, host fail2ban needs the filters that
interpret them. Those filters are privileged host configuration: WordPress
emits evidence, but the host administrator controls what fail2ban trusts and
how it responds. Containerisation does not change that authority boundary and
is not a reason to give WordPress access to ``/etc/fail2ban`` or its equivalent.

The shipped filter sources remain in the installed plugin's ``filters.d``
directory, which may now be inside the container. Follow
:ref:`configuration__fail2ban` to copy the required filters into the host's
fail2ban ``filter.d`` directory and configure the jails. If the plugin files
are not otherwise visible on the host, retrieve them into an
administrator-controlled working directory; for example, after adjusting the
Compose service and plugin paths::

   docker compose cp wordpress:/var/www/html/wp-content/plugins/wp-fail2ban/filters.d ./wp-fail2ban-filters

The administrator must review and install those copies using the normal
procedure. The host copies are the filters fail2ban loads, and
:ref:`operating_filters` remains the maintenance procedure after plugin
updates.

Ban on the Docker forwarding path
---------------------------------

The logging path is now connected, but the normal firewall path is still
different. Published traffic for a bridge-network container follows the host's
forwarding path. A fail2ban rule in the normal ``INPUT`` chain can therefore
run successfully while leaving the published WordPress port reachable.

With Docker's iptables backend, Docker jumps from ``FORWARD`` to the
Docker-provided ``DOCKER-USER`` chain before its own forwarding rules. The
chain is for administrator rules. Put the WordPress jail's rule there; do not
edit Docker-managed chains.

Starting with the jails in :ref:`configuration__fail2ban`, retain their log
sources and policies and add only the Docker-specific action settings:

.. code-block:: ini

   [wordpress-hard]
   banaction = iptables-multiport
   chain = DOCKER-USER

Apply the same ``banaction`` and ``chain`` settings to every |WPf2b| jail that
must protect the published service. ``iptables-multiport`` is the upstream
fail2ban action name; use the equivalent installed iptables action if the host
package deliberately changes it. Upstream's jail action shortcut passes the
jail's ``chain`` parameter to that action, whose configurable chain defaults to
``INPUT``. Validate the installed fail2ban version and action with
``fail2ban-client -t`` rather than assuming that a custom action honours the
parameter. ``DOCKER-USER`` sees the container destination after Docker's port
translation, so keep ``port`` aligned with the container's listening ports
(normally ``http,https``), even when the published host ports differ.

.. note:: Docker firewall backend

   This example requires Docker's iptables firewall backend. The ``iptables``
   command can itself use the ``iptables-nft`` compatibility frontend; that is
   not the same as deliberately selecting Docker's explicit nftables backend.
   Docker's nftables backend does not create ``DOCKER-USER``. Administrator
   rules instead belong in a separate nftables table and base chain, not in
   Docker's tables. See Docker's current `iptables firewall documentation
   <https://docs.docker.com/engine/network/firewall-iptables/>`_ and `nftables
   firewall documentation
   <https://docs.docker.com/engine/network/firewall-nftables/>`_. A complete
   native-nftables recipe is outside this page.

Check the client address
------------------------

Bridge networking alone does not require trusted-proxy configuration. When a
visitor reaches WordPress directly through a published port, keep the normal
client-address behaviour and verify the address recorded in the host message.

If nginx, Traefik, HAProxy, or another reverse-proxy container is WordPress's
immediate peer, PHP can see that proxy's address instead. Configure |WPf2b|
using :ref:`feature-trusted-proxies` so the recorded and later banned address
is the visitor address. Trust only the actual proxy addresses or appropriately
bounded ranges required by that design. Do not trust an entire Docker network
merely because the proxy is attached to it.

Verify the complete path
------------------------

Follow the test precautions in :ref:`installation_verifying`, using a source
address that can safely be banned and from which the published service can be
tested. Follow the evidence from inside the container to the observable result.

WP fail2ban inside the container
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Enable ``LOG_PERROR`` as described above and trigger activity known to produce
a message matched by the ``wordpress-hard`` jail for an enabled feature. Look
for that message in the container output exposed by the PHP runtime. Finding it
shows that |WPf2b| produced the message. If it is absent, first account for any
PHP-FPM or container redirection of worker standard error.

Container to host logging
^^^^^^^^^^^^^^^^^^^^^^^^^

Find the same message in the host log file or journal. This shows that PHP's
syslog message crossed the container boundary and reached the host logging
service. A Last 5 entry shows only that |WPf2b| attempted to write the syslog
message; it does not establish host delivery.

Host fail2ban
^^^^^^^^^^^^^

Confirm that the host ``wordpress-hard`` jail reads that source and that its
installed filter matches the message. Use ``fail2ban-regex`` as described in
:ref:`configuration__fail2ban`. Reach the jail threshold and confirm that the
test source appears in ``fail2ban-client get wordpress-hard banip``. The
jail-specific ``fail2ban-client status wordpress-hard`` provides a summary;
bare ``fail2ban-client status`` reports server-level status instead.

Docker firewall path
^^^^^^^^^^^^^^^^^^^^

Inspect the host firewall and confirm that the jail's jump is in
``DOCKER-USER`` and that the published service's packets reach it.
``iptables -L DOCKER-USER -n -v`` shows this backend's rules and packet
counters. This establishes that the ban action changed Docker's forwarding
path, not that the client has yet observed the block.

Observable result
^^^^^^^^^^^^^^^^^

From the banned source, make an HTTP or HTTPS request to the published
WordPress service and confirm that it is unreachable. A container-side message,
host log entry, filter match, fail2ban ban entry, or firewall rule alone does
not prove that the visitor was blocked.

Remove the test ban through fail2ban, for example with
``fail2ban-client set wordpress-hard unbanip 198.51.100.20`` after replacing
the documentation address with the test source, and confirm access returns.

Troubleshooting
---------------

Follow the same boundaries to find where the evidence stops:

* **No message from WP fail2ban:** check that the test activity exercises an
  enabled feature. Use ``LOG_PERROR`` where the PHP runtime exposes worker
  standard error, accounting for any output redirection by the image.
* **Message on standard error but not in the host log or journal:** check the
  host syslog socket, its bind mount and permissions, and the host's facility
  routing.
* **Message in the host source but not counted by fail2ban:** check the jail's
  source and the installed filter.
* **Address appears banned but WordPress remains reachable:** confirm that the
  action targets ``DOCKER-USER``, that its ports are the container-side service
  ports, and that the published traffic traverses the chain.
* **Wrong address is banned:** inspect any reverse proxy and apply the existing
  trusted-proxy configuration rather than broadening trust to the Docker
  network.
