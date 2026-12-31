**D.1 | Components**
========================


.. _rivt-dist:

**D.1-2** rivt Distribution
------------------------------------------------------------------------------

The rivt distribution includes *VSCode* `VSCode <https://code.visualstudio.com/>`
for editing and managing *rivt-docs*. 

rivt folders include markdown help files that can be accessed from VSCode and
other IDE's

======================= =====================================================
Purpose                    Link
======================= =====================================================
Editing                     `VSCode <https://code.visualstudio.com/>`_  
rivt Extensions             :ref:`rivtstudio-settings`
======================= =====================================================


Cell notation can be used to create navigation panels. Note that
Ctrl+Alt+C inserts a cell label (# %%) followed by the section title if the
cursor is on the first line of the section.

---------------------------------


**D.1-3** VSCode and rivtstudiospaces
-----------------------------------------------------------------------------

*CodeSpaces* is a cloud based GitHub implementation of VSCode with a large
set of extensions, including collaboration and versioning support. 

======================= =====================================================
Purpose                    Link
======================= =====================================================
Editing                     `VSCode <https://code.visualstudio.com/>`_  
rivt Extensions             :ref:`rivtstudio-settings`
Version Control             `Git <https://git-scm.com>`_
======================= =====================================================

*GitHub Codespaces* is a VSCode cloud-based development environment connected
to GitHub files. It can be set up with *rivt extensions* that provide a complete
rivt editing and collaboration environment in the cloud.

*rivtstudiospace* is a cloud based rivt installation that may be 
forked into a personal GitHub repository.


.. _rivtstudio-settings:

**D.1-11** VSCode Profile
---------------------------------------------------------------------------

Workspace extension and other settings are stored in the *.vscode* folder and
should be included as part of a *report folder*. Settings that affect the
*rivt* editing and execution environment incldue:

- rivt.code-snippets
- settings.json (extension settings)
- tasks.json
- launch.json

Global settings can be exported and imported using VSCode Profiles. VSCode
*rivt* extensions and settings may be installed from this link.







.. toctree::
   :maxdepth: 1
   :hidden:

   rvD02-extensions.rst
   rvD03-depend.rst
   rvD04-collab.rst
  
