
.. raw:: latex

    \pagestyle{plain}
    \thispagestyle{plain}
    %% Suppress all TOC entries for the overview chapter (sections, subsections,
    %% Copyright addcontentsline) — restored just before \sphinxtableofcontents
    %% so chapters from Introduction onward appear in the TOC normally.
    \let\osiaorigaddcontentsline\addcontentsline
    \renewcommand{\addcontentsline}[3]{}

.. _chapter-overview:

Proposed terms and definitions for agentic AI: agents, parties, tasks and roles
===============================================================================

.. only:: html

    **Contribution FG-TIDA-WG0-060 to WG0 (Use Cases, Taxonomy and Terminology)**

.. raw:: latex

    \begin{center}\textbf{Contribution FG-TIDA-WG0-060 to WG0 (Use Cases, Taxonomy and Terminology)}\end{center}

Abstract
--------

This contribution proposes a set of terms and definitions to WG0 for the FG-TIDA glossary.

The terms cover the AI agent itself, the parties around it (principal, subject, user,
creator, deployer), the work it is given (task, context, job, intent, action) and the
roles that agents take in an interaction (agent client, agent server, holder agent,
verifier agent). The contribution also lists the points on which WG0 is invited to
decide, in particular the relation between "user" and "principal" and between "job" and
"task", and two terms that remain to be defined.

This contribution targets an existing working group, WG0.

History
-------

.. list-table::
    :header-rows: 1
    :widths: 10 40 16 14 20

    * - Version
      - Document
      - Date
      - Focus Group
      - Working Group
    * - 0.6
      - Proposed terms and definitions for agentic AI: agents, parties, tasks and roles
      - 2026-11-26
      - TIDA
      - WG0

To access this Document as a PDF, open the published documentation site in your web
browser and click the PDF download link, or navigate directly to
https://debora-com.github.io/Agentic_Terminology/specification.pdf.

Authors
-------

.. list-table::
    :header-rows: 1
    :widths: 30 40 30

    * - Name
      - Affiliation
      - Contact
    * - Debora Comparin
      - Thales; Co-Chair, FG-TIDA
      - debora.comparin@thalesgroup.com
    * - Ward Duchamps
      - Thales
      - \-
    * - Paul Sydney Orozco
      - Thales
      - \-
    * - Alejandro Yonatan Arguello
      - Thales
      - \-
    * - Frank Van Damme
      - Thales
      - \-

Keywords
--------

Agentic AI; AI agent; terminology; principal; subject; task; agent client; agent server;
agent instance.

.. raw:: latex

    \newpage
    \osiacenternextsection

Foreword
--------

This document is a contribution to FG-TIDA WG0. It has not been adopted by the working
group.

WG0 maintains the FG-TIDA glossary. Its charter asks it to start from terminology that
already exists, to record the source of each definition, and to flag the terms that carry
more than one definition.

This contribution offers WG0 a first set of terms for agentic AI. They are proposed as
candidate entries: WG0 is invited to take them into the glossary, to align them with the
definitions of other working groups, and to resolve the points listed in clause 4.

.. raw:: latex

    %% Copyright notice commented out. To restore, uncomment the lines below.
    %% \vspace{4em}
    %% \begin{center}\textcopyright{} ITU 2024\end{center}
    %%
    %% \medskip
    %% All rights reserved. No part of this publication may be reproduced, by any means whatsoever, without the
    %% prior written permission of ITU.

    %% Restore \addcontentsline so the TOC below (and Chapter 1 onward) populate.
    \let\addcontentsline\osiaorigaddcontentsline
    \sphinxtableofcontents
    \osiamainmatter

.. toctree::
    :maxdepth: 3
    :numbered:
    :hidden:

    chapters/01_references
    chapters/02_definitions
    chapters/03_abbreviations
    chapters/04_points_for_wg0
