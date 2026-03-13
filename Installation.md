---

This page is currently being rewritten. The old installation manual page is here: [[Installation (OLD)]]

---

This tutorial describes a complete installation and configuration of ReCodEx on RHEL-compatible systems (we use [AlmaLinux](https://almalinux.org/) 10). Some details may vary for other systems (RPM packages are released for el10 systems only) and possibly also change in the future. We also have experience running ReCodEx on Debian-based systems, but we do not provide deb packages for installation (modules need to be installed from git repositories).

We are trying to make this tutorial for Linux noobs, but some admin skills are still required.

For more details about the individual modules (and possibly installation from the repos), please see their readme pages on GitHub:

* [Web Application](https://github.com/ReCodEx/web-app)
* [Core and REST API](https://github.com/ReCodEx/api)
* [Broker](https://github.com/ReCodEx/broker)
* [Monitor](https://github.com/ReCodEx/monitor)
* [Worker](https://github.com/ReCodEx/worker)
* [Cleaner](https://github.com/ReCodEx/cleaner)

The web app and the core module (REST API) are essential in all cases. The broker interconnects the core module and the backend workers. The worker module can be deployed multiple times (possibly on different machines) to match your scaling needs, and the cleaner module assists the worker with the removal of old files. The monitor module is optional (though recommended) and provides a WebSocket interface for monitoring the state of backend jobs (interconnects the web application with the broker directly).

The installation is divided into steps:

1) [[Prerequisites|Installation: Prerequisites]]
2) [[Installing main modules|Installation: Main modules]]
3) [[Installing workers|Installation: Workers]]
4) [[Setting up runtime environments|Installation: Runtime environments]]
5) [[Final words|Installation: Finalization]]
