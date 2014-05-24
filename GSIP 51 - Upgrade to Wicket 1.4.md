GSIP 51 - Upgrade to Wicket 1.4
===============================

Overview
--------

{excerpt}Upgrading the GeoServer UI to Wicket 1.4.{excerpt}

{toc:maxLevel=2}

#### Proposed By

Justin Deoliveira

#### Assigned to Release

2.1-beta2

#### State

Under Discussion, In Progress, **Completed**, Rejected, Deferred

{anchor:motivation}

Motivation
----------

Currently GeoServer sits on the Wicket 1.3 stream. The current stable
wicket version is 1.4 and soon to be 1.5. Most new extensions that are
available are not wicket 1.3 compatible.

{anchor:proposal}

Proposal
--------

The details of the switch over were described in a recent
[email](http://sourceforge.net/mailarchive/forum.php?thread_name=AANLkTik2qPhtRa247Z-Xt5ni%2BjMCf621pZ7hs3z9beuu%40mail.gmail.com&forum_name=geoserver-devel)
to the developer list. The current patch is found
[here](http://github.com/jdeolive/geoserver/commit/775dd700c10e7c98a31b8956468f35d1b80f6c3f)

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

Wicket 1.4 will undoubtedly break any code written against wicket 1.3.
The changes are mechanical and described in the wicket [migration
guide|https://cwiki.apache.org/WICKET/migrating-to-wicket–14.html].

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani:\
Ben Caradoc Davies: +1\
Simone Giannecchini:\
Jody Garnett: +1\
Rob Atkinson: +0\
Mark Leslie:

{anchor:links}

Links
-----

[JIRA Task|]\
[Email Discussion|]\
[Wiki Page|]
